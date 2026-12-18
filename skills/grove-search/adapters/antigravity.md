# アダプタ: Antigravity CLI (`agy`)

Antigravity CLI（`agy`）を本体にして `grove-search` を動かすときの環境変数と操作手順（元リポジトリ `antigravity/grove-search` と 1 対 1 対応。本体対話の流れは 2026-12 時点で未検証、子 `agy -p` は 2026-12-04 に agy 1.5.24 で実測）。

## 環境の前提と変数

- **日付取得**: `date +%F`
- **作業場所**: `~/research/grove-search/<slug>/`
  - 問いの書き出し: `brief.md`
  - 周ごとの作業フォルダ: `R=~/research/grove-search/<slug>/rounds/r<N>`、探索ルートごと: `W=$R/<探索ルート id>`
  - 台帳: `ledger.md`、出典表: `sources.tsv`
  - 成果物: `report.md` に書き、要点を会話で返す
- **返却形式**: `references/search-protocol.md` の **A. JSONL 形式**（`findings.jsonl`, `leads.jsonl`）
- **本体の一次資料照合**: 結論に効く値や主張は、本体が承認を得て `curl` で一次資料を取得し原文と照らす（CLI のモデルには `read_url_content` が渡らない。2026-12-04、agy 1.5.24 で実測）。通常のサインインでは本体の `search_web` が使えるが、OpenRouter 等のゲートウェイ経由では動かない（同実測）。検索は検索役に任せる
- **予算申告**: 既定は最大 3 周、1 周に検索役 6 本まで。「検索役 `<種類>` を最大 N 本（Luna は ChatGPT サブスク枠、Haiku は Claude の利用枠、agy は Antigravity の利用枠）」と一言伝えてから始める

## 1. 検索役の選び方と事前確認

既定は Codex の GPT シリーズの最新の Luna（`codex exec`、付属の `web_search`）。判定が通らなければ Claude Code の Haiku（`claude -p --model haiku`、WebSearch / WebFetch）にする。Antigravity CLI（`agy -p`）はユーザーの指示があるときだけ使い、既定の切り替え先にしない。Codex も Claude Code も使えないときは、ユーザーに `agy` を検索役にしてよいかを尋ねる（勝手に切り替えない）。通常のサインインでは `agy` は付属の `search_web` で検索できるが、OpenRouter 等のゲートウェイ経由では `search_web` が動かず検索役には使えない。

Luna の slug はバージョンごとに変わる。`~/.codex/models_cache.json` のうち一覧に出ている（`visibility` が `hide` でない）`gpt-<版>-luna` からバージョンが最大のものを選び、`$LUNA` に入れて渡す。

```bash
LUNA=$(python3 -c 'import json,os,re;ms=json.load(open(os.path.expanduser("~/.codex/models_cache.json")))["models"];v=[(tuple(map(int,g[1].split("."))),m["slug"]) for m in ms if m.get("visibility")!="hide" for g in [re.fullmatch(r"gpt-(\d+(?:\.\d+)*)-luna",m["slug"])] if g];print(max(v)[1] if v else "")')
codex login status < /dev/null 2>&1 | grep -q 'Logged in'   && [ -n "$LUNA" ] && echo "codex $LUNA"
# 通らなければ Haiku (claude -p --model haiku)
command -v claude >/dev/null && claude auth status < /dev/null
# agy を使う場合の確認
command -v agy >/dev/null && agy --version
```

| 検索役 | Web 検索と本文取得 | 費用 |
|---|---|---|
| Codex + Luna (`$LUNA`) | 付属の `web_search`（`-c tools.web_search=true`）。検索、ページを開くこと、ページ内の検索ができる | ChatGPT サブスク枠 |
| Haiku | `claude -p` の WebSearch / WebFetch | Claude の利用枠。費用は `out.json` の `.total_cost_usd` で検索役ごとに分かる |
| agy | 付属の `search_web`（通常のサインイン）と `curl`（`read_url_content` はモデルに渡らない。ゲートウェイ経由では `search_web` が動かない） | Antigravity の利用枠 |

## 2. 起動手順（`$R/launch.sh` で 1 回の承認にまとめる）

`agy` はシェルのコマンドに承認を求めるため、1 周分の起動を 1 つのスクリプト `$R/launch.sh` に書き、`bash "$R/launch.sh"` で 1 回の承認でまとめて起動する。毎回承認する代わりに、ユーザーが `~/.gemini/antigravity-cli/settings.json` の `permissions.allow` に `command(bash)`、`command(python3)`、`command(codex)`、`command(claude)`、`command(curl)` などを足す運用もできる（本体は設定を書き換えず、足す規則を提案する）。

`agy` はシェルを sandbox に入れないため、子の `codex exec` や `claude -p` はそのまま `$W` に `findings.jsonl` と `leads.jsonl` を書ける。

### Codex Luna（`$R/launch.sh` 先頭で `LUNA` を解決し `W` ごとに並べる）

```bash
mkdir -p "$W"
(exec timeout 1800 codex exec -m "$LUNA" -C "$W" --skip-git-repo-check -s workspace-write    -c tools.web_search=true --ephemeral -o "$W/final.txt" --json    "$(cat "$W/prompt.md")" < /dev/null > "$W/events.jsonl" 2> "$W/stderr.log") &
echo $! > "$W/pid"
```

- `< /dev/null` を必ず付ける。標準入力を開いたままだと入力待ちで止まる。stderr の 1 行目の `Reading additional input from stdin...` は正常である
- `events.jsonl` に `Selected model is at capacity` が出て即終了したら 1〜2 分おいて 1 回だけ再試行し、駄目なら Haiku に切り替える
- 検索と閲覧の回数: `grep -oE '"type":"(web_search|open_page)"' "$W/events.jsonl" | sort | uniq -c`

### Haiku（`$R/launch.sh` に `W` ごとに並べる）

```bash
mkdir -p "$W"
(cd "$W" && exec timeout 1800 claude -p --model haiku --permission-mode dontAsk    --tools "WebSearch,WebFetch,Read,Write" --allowedTools "WebSearch,WebFetch,Read,Write"    --disable-slash-commands --no-session-persistence --output-format json    "$(cat "$W/prompt.md")" < /dev/null > "$W/out.json" 2> "$W/stderr.log") &
echo $! > "$W/pid"
```

- `--tools` で Web 検索と読み書きだけに絞り、`--permission-mode dontAsk` で残りを確認なしに拒否させる。Bash も Agent も渡さない
- 結果は `out.json` の `.result`、費用は `.total_cost_usd`、拒否されたツール呼び出しは `.permission_denials` である。`.is_error` が true なら認証切れか利用上限である。ログインはユーザー自身の端末で行う

### agy（ユーザー指示時のみ、`$R/launch.sh` に `W` ごとに並べる）

```bash
mkdir -p "$W"
(cd "$W" && exec timeout 1800 agy -p "$(cat "$W/prompt.md")" --model <model> --output-format json --mode accept-edits --settings '{"permissions":{"allow":["command(curl)"]}}' --print-timeout 25m --log-file "$W/agy.log" < /dev/null > "$W/result.json" 2> "$W/stderr.log") &
echo $! > "$W/pid"
```

- 結果は `$W/result.json` の `.response`、`.status` が `SUCCESS` でなければ失敗。`curl` のみ許可し、許可外のシェルコマンドは `.denied_actions` に出る

## 3. 完了待ちと停止

コマンドの待ち時間の上限を避けるため、`until` ループに 20 分（1200 秒）の上限を付けて待ち、`RUNNING` が残っていれば同じ呼び出しを繰り返す。

```bash
end=$((SECONDS+1200))
until [ "$SECONDS" -ge "$end" ]; do
  alive=0
  for p in "$R"/*/pid; do
    kill -0 "$(cat "$p")" 2>/dev/null && alive=$((alive+1))
  done
  [ "$alive" -eq 0 ] && break
  sleep 30
done
for p in "$R"/*/pid; do
  d=$(dirname "$p")
  kill -0 "$(cat "$p")" 2>/dev/null     && echo "RUNNING $(basename "$d")"     || echo "FINISHED $(basename "$d")"
done
```

30 分を過ぎても `RUNNING` のままの検索役は `kill "$(cat "$W/pid")"` で止め、そこまでの成果物を回収する（`pkill -f codex` や `pkill -f agy` は使わない）。回収時は `findings.jsonl`、`leads.jsonl`、最終メッセージ（Codex は `final.txt`、Haiku は `out.json` の `.result`、agy は `result.json` の `.response`）を読む。

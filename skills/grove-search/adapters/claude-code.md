# アダプタ: Claude Code

Claude Code を本体にして `grove-search` を動かすときの環境変数と操作手順（元リポジトリ `claude-code/grove-search` と 1 対 1 対応）。

## 環境の前提と変数

- **日付取得**: `date +%F`
- **作業場所**: `~/research/grove-search/<slug>/`
  - 問いの書き出し: `brief.md`
  - 周ごとの作業フォルダ: `R=~/research/grove-search/<slug>/rounds/r<N>`、探索ルートごと: `W=$R/<探索ルート id>`
  - 台帳: `ledger.md`、出典表: `sources.tsv`（id、URL、公開日、一次/二次、出典系統、どの探索ルートで見つけたか）
  - 成果物: `report.md` に書き、要点を会話で返す
- **返却形式**: `references/search-protocol.md` の **A. JSONL 形式**（`findings.jsonl`, `leads.jsonl`）
- **本体の一次資料照合**: `WebFetch` で一次資料を開いて原文と照らす
- **予算申告**: 既定は最大 3 周、1 周に検索役 6 本まで。「検索役 `<種類>` を最大 N 本（Luna は ChatGPT サブスク枠、Haiku は Claude の利用枠、agy は Antigravity の利用枠）」と一言伝えてから始める

## 1. 検索役の選び方と事前確認

既定は Codex の GPT シリーズの最新の Luna（`codex exec`、付属の `web_search`）である。下の判定が通らなければ Claude Code の最新の Haiku（Agent ツール、WebSearch / WebFetch）にする。Antigravity CLI（`agy`）はユーザーの指示があるときだけ検索役に使い、既定の切り替え先にしない。通常の使い方（Google アカウントのサインイン）では `agy` は付属の `search_web` で検索できるが、OpenRouter などのゲートウェイ経由では `search_web` が動かず（2026-12-04、agy 1.5.24 で実測）、検索役には使えない。

Luna の slug はバージョンごとに変わる。`~/.codex/models_cache.json` のうち一覧に出ている（`visibility` が `hide` でない）`gpt-<版>-luna` からバージョンが最大のものを選び、`$LUNA` に入れて渡す。起動する前に、次のコマンドを同じシェルで実行しておく。

```bash
LUNA=$(python3 -c 'import json,os,re;ms=json.load(open(os.path.expanduser("~/.codex/models_cache.json")))["models"];v=[(tuple(map(int,g[1].split("."))),m["slug"]) for m in ms if m.get("visibility")!="hide" for g in [re.fullmatch(r"gpt-(\d+(?:\.\d+)*)-luna",m["slug"])] if g];print(max(v)[1] if v else "")')
codex login status < /dev/null 2>&1 | grep -q 'Logged in'   && [ -n "$LUNA" ] && echo "codex $LUNA"
# 通らなければ Haiku (Agent ツール、model: haiku)
# agy を使う場合の確認
command -v agy >/dev/null && agy --version
```

| 検索役 | Web 検索と本文取得 | 費用 |
|---|---|---|
| Codex + Luna (`$LUNA`) | 付属の `web_search`（`-c tools.web_search=true`）。検索、ページを開くこと、ページ内の検索ができる | ChatGPT サブスク枠 |
| Haiku | Claude Code の WebSearch / WebFetch | Claude の利用枠 |
| agy | 付属の `search_web`（通常のサインイン）と `curl`（`read_url_content` はモデルに渡らない。ゲートウェイ経由では `search_web` が動かない） | Antigravity の利用枠 |

## 2. 検索役の起動・待機・停止

探索ルートごとに `$W/prompt.md` に `references/search-protocol.md` の指示を書いて起動する。

### Codex Luna の起動

```bash
mkdir -p "$W"
(exec codex exec -m "$LUNA" -C "$W" --skip-git-repo-check -s workspace-write    -c tools.web_search=true --ephemeral -o "$W/final.txt" --json    "$(cat "$W/prompt.md")" < /dev/null > "$W/events.jsonl" 2> "$W/stderr.log") &
echo $! > "$W/pid"
```

- `< /dev/null` を必ず付ける。標準入力を開いたままだと入力待ちで止まる。stderr の 1 行目の `Reading additional input from stdin...` は正常
- `events.jsonl` に `Selected model is at capacity` が出て即終了したら、サーバー側の混雑である。1〜2 分おいて 1 回だけ再試行し、それでも駄目なら Haiku に切り替える
- 複数の検索役を同時に起動するときは、上のコマンドを `W` ごとに繰り返す。終了したかどうかは `kill -0 "$(cat "$W/pid")"` で確かめる（別の呼び出しから `wait` は効かない）
- 検索と閲覧の回数: `grep -oE '"type":"(web_search|open_page)"' "$W/events.jsonl" | sort | uniq -c`

### Haiku の起動（Agent ツール）

`Agent` ツールを `model: "haiku"`、`subagent_type: "general-purpose"`、`run_in_background: true` で呼び、`prompt.md` の中身をそのまま渡す。作業ディレクトリは指示の中に `$W` の絶対パスで書く。完了通知を待ってから回収する。

### agy の起動（ユーザー指示時のみ）

起動の形、ファイル書き込み、`curl` 許可とシェル拒否の挙動は 2026-12-04 に agy 1.5.24 で実測。

```bash
mkdir -p "$W"
(cd "$W" && exec timeout 1800 agy -p "$(cat "$W/prompt.md")" --model <model> --output-format json --mode accept-edits --settings '{"permissions":{"allow":["command(curl)"]}}' --print-timeout 25m --log-file "$W/agy.log" < /dev/null > "$W/result.json" 2> "$W/stderr.log") &
echo $! > "$W/pid"
```

- 結果は `$W/result.json` の `.response` に入る。`.status` が `SUCCESS` でなければ失敗
- `--mode accept-edits` で `$W` へのファイル書き込みが通る。CLI のモデルには `read_url_content` が渡らないので `--settings '{"permissions":{"allow":["command(curl)"]}}'` で `curl` だけ許可してページを取得させる。許可していないシェルコマンドはヘッドレスでは拒否され、exit 0 のまま `result.json` の `.denied_actions` に出る
- 複数同時起動時は `kill -0 "$(cat "$W/pid")"` で終了を確かめる

### 完了待ちと停止

- Codex / agy の検索役で 30 分を過ぎても止まらないものは `kill "$(cat "$W/pid")"` で止める（`pkill -f codex` は他のセッションを巻き込むので使わない）
- Haiku の検索役は Agent ツールの完了通知を待つ
- 回収時は `findings.jsonl`、`leads.jsonl`、最終メッセージ（Codex は `final.txt`、agy は `result.json` の `.response`、Haiku は完了通知）を読む

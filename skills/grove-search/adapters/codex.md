# アダプタ: Codex CLI

Codex CLI を本体にして `grove-search` を動かすときの環境変数と操作手順（元リポジトリ `codex/grove-search` と 1 対 1 対応）。

## 環境の前提と変数

- **日付取得**: `date +%F`
- **作業場所**: `~/research/grove-search/<slug>/`（Codex の `workspace-write` では範囲外になることがあるため、書けなければ下の「4. 親 Codex の sandbox 設定」に従う）
  - 問いの書き出し: `brief.md`
  - 周ごとの作業フォルダ: `R=<作業場所>/rounds/r<N>`、探索ルートごと: `W=$R/<探索ルート id>`
  - 台帳: `ledger.md`、出典表: `sources.tsv`
  - 成果物: `report.md` に書き、要点を会話で返す
- **返却形式**: `references/search-protocol.md` の **A. JSONL 形式**（ただし Luna 検索役は下の「ファイルを書かせない」分割ルールを適用）
- **本体の一次資料照合**: Codex の `web_search` でページを開いて原文と照らし合わせる（`web_search` が無効なら検索役 1 体に確認だけを依頼する）
- **予算申告**: 既定は最大 3 周、1 周につき検索役 6 本まで。「検索役 `<種類>` を最大 N 本（Luna は ChatGPT サブスク枠、Haiku は Claude の利用枠、agy は Antigravity の利用枠）」と一言伝えてから始める

## 1. 検索役の選び方と事前確認

既定は Codex の Luna（付属の `web_search`）とする。判定が通らなければ Claude Code の Haiku（`claude -p --model haiku`、WebSearch / WebFetch）にする。本体と同じ設定で足りても、検索役は `spawn_agent` ではなく別プロセスで起動する（モデルを Luna の最新版に固定し、検索役ごとに作業ディレクトリと pid を分けるため）。Antigravity CLI（`agy`）はユーザーの指示があるときだけ使い、既定の切り替え先にしない（OpenRouter 等のゲートウェイ経由では `search_web` が動かず検索役には使えない。2026-12-04、agy 1.5.24 で実測）。

Luna の slug はバージョンごとに変わる。`~/.codex/models_cache.json` のうち一覧に出ている（`visibility` が `hide` でない）`gpt-<版>-luna` からバージョンが最大のものを選び、`$LUNA` に入れて渡す。起動と同じ `exec` の呼び出しの中で先に以下を実行しておく。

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
| Codex + Luna (`$LUNA`) | 付属の `web_search`（`-c tools.web_search=true`）。検索、ページを開く操作、ページ内の検索ができる | ChatGPT サブスク枠 |
| Haiku | `claude -p` の WebSearch / WebFetch | Claude の利用枠。費用は `out.json` の `.total_cost_usd` で検索役ごとに分かる |
| agy | 付属の `search_web`（通常のサインイン）と `curl`（`read_url_content` はモデルに渡らない。ゲートウェイ経由では `search_web` が動かない） | Antigravity の利用枠 |

## 2. 検索役の起動（1 回の `exec` に起動と待機をまとめる）

`exec` ツールの 1 回の待機は最長 30 分で、**呼び出しが終わるとバックグラウンド起動した検索役も止まる**。そのため、1 周分の起動と待機を 1 回の `exec` 呼び出しにまとめ、検索役は 25 分以内に収める（Codex Luna と Haiku は `timeout 1500`、agy は `--print-timeout 25m` と `timeout 1800`）。

### Codex Luna の起動

```bash
mkdir -p "$W"
(exec timeout 1500 codex exec -m "$LUNA" -C "$W" --skip-git-repo-check -s workspace-write    -c tools.web_search=true --ephemeral -o "$W/final.txt" --json    "$(cat "$W/prompt.md")" < /dev/null > "$W/events.jsonl" 2> "$W/stderr.log") &
echo $! > "$W/pid"
```

- `< /dev/null` を必ず付ける。stderr 1 行目の `Reading additional input from stdin...` は正常
- `events.jsonl` に `Selected model is at capacity` が出て即終了したら 1〜2 分おいて 1 回だけ再試行し、駄目なら Haiku に切り替える
- **Luna の検索役にはファイルを書かせない**: 親の Codex の sandbox の中では、子の codex が張る sandbox からの書き込みが拒否され、`findings.jsonl` が書けない（`-o` の `final.txt` は codex 本体が書くので残る）。そのため、`prompt.md` の返却指示を次の文面に差し替え、回収時に親が `awk` で分割する。

```text
ファイルは書かない。最終メッセージに、次の 3 つをこの順で出す。JSON の行は行頭から書き、字下げやコードブロックで囲まない。
1 行目から `=== findings` の行までは 10 行以内の要約(件数、最も重要な 3 件、行き止まりになった入口と、どの語で探し何が無かったか)。
`=== findings` の行のあとに、見つけた事実を 1 行 1 件の JSON で(形は下の findings.jsonl。origin を必ず入れる)。
`=== leads` の行のあとに、まだ掘っていない手がかりを 1 行 1 件の JSON で(形は下の leads.jsonl)。
```

```bash
touch "$W/findings.jsonl" "$W/leads.jsonl"
awk -v d="$W" '/^=== findings/{f=d"/findings.jsonl";next} /^=== leads/{f=d"/leads.jsonl";next} f&&/^\{/{print > f}' "$W/final.txt"
```

- 検索と閲覧の回数: `grep -oE '"type":"(web_search|open_page)"' "$W/events.jsonl" | sort | uniq -c`

### Haiku の起動（`claude -p`）

```bash
mkdir -p "$W"
(cd "$W" && exec timeout 1500 claude -p --model haiku --permission-mode dontAsk    --tools "WebSearch,WebFetch,Read,Write" --allowedTools "WebSearch,WebFetch,Read,Write"    --disable-slash-commands --no-session-persistence --output-format json    "$(cat "$W/prompt.md")" < /dev/null > "$W/out.json" 2> "$W/stderr.log") &
echo $! > "$W/pid"
```

- `--tools` で Web 検索と読み書きだけに絞り、`--permission-mode dontAsk` で残りを確認なしに拒否させる（Bash も Agent も渡さない）
- 結果は `out.json` の `.result`、費用は `.total_cost_usd`、拒否は `.permission_denials`、`.is_error` が true なら認証切れか利用上限
- 親 Codex の `exec` から起動するときは、4 節の `--add-dir` が要る（無いと `~/.claude` に書けず落ちる）

### agy の起動（ユーザー指示時のみ）

```bash
mkdir -p "$W"
(cd "$W" && exec timeout 1800 agy -p "$(cat "$W/prompt.md")" --model <model> --output-format json --mode accept-edits --settings '{"permissions":{"allow":["command(curl)"]}}' --print-timeout 25m --log-file "$W/agy.log" < /dev/null > "$W/result.json" 2> "$W/stderr.log") &
echo $! > "$W/pid"
```

- 親 Codex の `exec` から起動するには 4 節の `--add-dir ~/.gemini` が要る（未検証）
- 結果は `$W/result.json` の `.response` に入る。`.status` が `SUCCESS` でなければ失敗である
- `--mode accept-edits` で `$W` へのファイル書き込みが通る（2026-12-04、agy 1.5.24 で実測）。CLI のモデルには `read_url_content` が渡らないので `--settings '{"permissions":{"allow":["command(curl)"]}}'` で `curl` だけ許可してページを取得させる。許可していないシェルコマンドはヘッドレスでは拒否され、exit 0（`status` は `SUCCESS`）のまま `result.json` の `.denied_actions` に出る（同実測）
- Luna の検索役で書いている「ファイルを書かせない」形は、`agy` には当てはめない（`agy` は `codex` の入れ子の sandbox を張らない）。ただし、ファイルの書き込みが拒否された場合は同じ形（最終メッセージに `=== findings` と `=== leads` の表を出させて親が分割する）に切り替える

## 3. 完了待ち（同じ `exec` 呼び出しの末尾に続ける）

```bash
end=$((SECONDS+1560))
while [ "$SECONDS" -lt "$end" ]; do
  alive=0; for p in "$R"/*/pid; do kill -0 "$(cat "$p")" 2>/dev/null && alive=$((alive+1)); done
  [ "$alive" -eq 0 ] && break; sleep 30
done
for p in "$R"/*/pid; do d=$(dirname "$p"); kill -0 "$(cat "$p")" 2>/dev/null   && echo "RUNNING $(basename "$d") events=$(wc -l < "$d/events.jsonl" 2>/dev/null)"   || echo "FINISHED $(basename "$d")"; done
```

`RUNNING` が残ったまま呼び出しが終わったら、その検索役は止まっている。成果物を回収し、足りなければ探索ルートを絞って次の周で起動し直す。手動停止は `kill "$(cat "$W/pid")"`（`pkill -f codex` は使わない）。

## 4. 親 Codex の sandbox 設定

- 検索役の `codex` は API 通信と `~/.codex` 書き込み、`claude` は `~/.claude` 書き込みと外部通信、`agy` は `~/.gemini` 書き込みと外部通信（未検証）を要する。親が `sandbox_mode = "workspace-write"` かつ `[sandbox_workspace_write] network_access = true` なら通信は通るが作業ディレクトリ外への書き込みはできない
- `~/research/grove-search/<slug>` も範囲外になるため、本体を `codex -C ~/research/grove-search` で起動するか、`--add-dir ~/research --add-dir ~/.codex --add-dir ~/.claude`（agy 併用なら `--add-dir ~/.gemini`）を付けて起動する。`~/.codex` と `~/.claude` は `-C` 起動時にも要る（無いと子の codex が `Operation not permitted` で即終了する）。どちらもできないときは今の作業ディレクトリ配下の `grove-search/<slug>` を作業場所にし、成果物の冒頭にその場所を書く
- 起動直後に権限エラーや `Operation not permitted` で落ちたら sandbox が原因。`approval_policy = "never"` では昇格できないため、ユーザーに承認つきで起動し直してもらうか、ユーザー自身の端末で起動してもらう。設定ファイルの変更はユーザーに確認してから行う
- 子の `codex` を `-s danger-full-access` にして入れ子の sandbox を外す形は使わない。2 節の「ファイルを書かせない」形で足りる

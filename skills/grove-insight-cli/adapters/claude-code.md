# アダプタ: Claude Code

Claude Code を本体にして `grove-insight-cli` を動かすときの環境変数と操作手順。

## ハーネスごとの操作

共有の `references/` にある記号と操作は、Claude Code では次のとおりに読む。

| 項目 | Claude Code での操作 |
|---|---|
| `{skill}` | `~/.claude/skills/grove-insight-cli`（`grove-insight` として配置している場合は読み替え） |
| `{skills}` | `~/.claude/skills` |
| 役の起動 | Agent ツール（`model: "fable"` など、`run_in_background: true`）。`role_backend` が `claude` 以外なら `scripts/role.py` |
| 同じ文脈で続きを頼む | `SendMessage`。`role.py` で起動した役は `--resume-from <前の name>` |
| 背景の実行と待ち方 | Bash の `run_in_background` で起動し、完了通知を待つ |
| ページを開く | `WebFetch` |
| 成果物を渡す | `SendUserFile`（使えなければ絶対パスを返答に書く） |

## 役割とハーネス切り替えの既定値

- **役（Fable / Opus / Sonnet / Haiku）**: `role_backend` の既定は Agent ツールの `claude`（`model: "fable"` / `"opus"` / `"sonnet"` / `"haiku"`）。ほかに `claude-cli`、`codex`、`agy` へ切替可能。`role_backend` が `claude` 以外の役は `scripts/role.py` で起動する
- **検索役（`worker`）の切り替え順**: `codex` が既定。使えなければ `claude-cli`（`claude -p`、既定は Haiku）、`claude -p` も使えなければ Agent ツールの `claude`（pick / ingest）に切り替える。`agy` はユーザーの指示があるときだけ使い、既定の切り替え先にはしない
- **実行記録の取り込み**: Agent ツールで起動した役（Fable、Opus、Sonnet、Haiku）は、終わったら本体が `python3 scripts/trajectory.py claude-agent "$DIR" <name> <agent の id>` で `roles/<name>/` に取り込み、起動した id と出力のパスを `docs/agents.md` に 1 行ずつ書く

## 0. 準備・予算申告での補足

- **理論の地図（手順 4）**: Fable のサブエージェントを 1 体、Agent ツールで起動する
- **予算の申告例（手順 7）**:
  「検索役 Luna（high）を最大 100 本・同時 8 本、統合と証拠の束に Terra（high）を節目ごとと枝ごと（ChatGPT サブスク枠）。理論の地図・論の設計・改訂と骨格・構成案に Fable を 2〜3 体、批判的監査と執筆に Opus 2 体、推敲と点検に Sonnet 2 体、要旨の検査に Haiku 1 体（Claude の利用枠）。目安 2.5〜3 時間」

## 2. 探索の起動・待ち方・節目操作

```bash
cd ~/.claude/skills/grove-insight-cli
nohup python3 scripts/grove.py run "$DIR" > "$DIR/grove.out" 2>&1 < /dev/null &
echo $! > "$DIR/grove.pid"
```

待つときは、節目か終了までバックグラウンドのコマンドで待つ（完了通知で戻ってくる）。短い sleep で制御を返す空のポーリングをしない。`K` は次に待つ節目の番号で、節目を 1 つ処理するたびに 1 ずつ進める（1, 2, 3, ...）。

```bash
K=1; until [ -f "$DIR/ckpt/$K.md" ] || grep -q FINISHED "$DIR/status.md" || ! kill -0 "$(cat "$DIR/grove.pid")"; do sleep 60; done
```

- **統合役の起動（節目手順 2）**: 統合役（Terra、`scripts/role.py`）をバックグラウンドで起動する
- **原文照合（節目手順 4）**: 本体が `WebFetch` で原文と照らし、`grove.py mark` でマークを付ける

## 5. 成果物の受け渡しと実績報告

- 成果物は `SendUserFile` で送る。`SendUserFile` が使えない環境では、成果物の絶対パスを返答に書く
- 終わったら実績（検索役の本数、トークン、所要時間、Claude サブエージェントの数）を報告する。Codex のトークンは `trajectories/index.tsv` と `grove.py status` に出る

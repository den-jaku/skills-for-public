# アダプタ: Codex

Codex を本体にして `grove-insight-cli` を動かすときの環境変数と操作手順。手順は共通コアと同じで、違うのは役の起動（`role_backend` の既定が `claude-cli`、使えなければ `codex`）、長く走るプロセスを `tmux` で sandbox の外で起動する点、exec ツールの 30 分の上限に備えた待ち方、ページの開き方と成果物の渡し方である。

## ハーネスごとの操作

共有の `references/` にある記号と操作は、Codex では次のとおりに読む。

| 項目 | Codex での操作 |
|---|---|
| `{skill}` | `~/.codex/skills/grove-insight-cli`（`grove-insight` として配置している場合は読み替え） |
| `{skills}` | `~/.codex/skills`（無いスキルは `~/.claude/skills` から読む） |
| 役の起動 | `scripts/role.py --as fable` など（`role_backend` の既定は `claude auth status` が通れば `claude-cli`、通らなければ `codex`）。`tmux` で sandbox の外で起動する |
| 同じ文脈で続きを頼む | `scripts/role.py` に `--resume-from <前の name>` を付ける |
| 長く走るプロセスの起動 | `grove.py run` と `role.py` は `tmux` の中で、昇格（sandbox の外での実行）の承認を得て起動する |
| 待ち方 | exec の 1 回の呼び出しは最長 30 分のため、25 分の上限（`end=$((SECONDS+1500))`）を付けた `until` のループを繰り返す。役の完了は `roles/<name>/status` の出現で待つ |
| ページを開く | Codex の Web 検索（`web_search`）。使えなければ照合を V ノードで検索役に頼む |
| 成果物を渡す | 絶対パスを返答に書く |

## 役割とハーネス切り替えの既定値

Codex 本体では Agent ツールが無いため、役はすべて `scripts/role.py` で起動する。

- **理論の地図、論の設計役（根幹）**: Fable の役（既定は `claude -p` の Fable。使えなければ Codex の Astra）
- **監査役、執筆役**: Opus の役（既定は `claude -p` の Opus。使えなければ Codex の Sol）
- **読者役、推敲役、中立レビュー**: Sonnet の役（既定は `claude -p` の Sonnet。使えなければ Codex の Terra）
- **要旨の検査**: Haiku の役（既定は `claude -p` の Haiku。使えなければ Codex の Luna、effort low）
- **検索役（`worker`）の切り替え順**: `codex` が既定。使えなければ `claude-cli`（`claude -p`、既定は Haiku）に切り替える。`agy` はユーザーの指示があるときだけ使い、既定の切り替え先にはしない
- **`role_backend` の既定値**: `claude auth status` が通れば `"claude-cli"`、通らなければ `"codex"`（ほかに `"agy"`）
- **実行記録**: 起動した役のハーネス、モデル、出力のパスは `docs/agents.md` に 1 行ずつ書く（`references/roles.md` 5 節）

## 長く走るプロセスの起動と sandbox 制約

実測（2026-12-04、Linux、codex-cli 0.172.0）では、Codex の sandbox の中で起動した子の `codex exec` はシェルの実行が `error building bubblewrap command` で失敗し、ファイルを書けなかった（直接起動すれば書けた）。また、sandbox の中で背景に回したプロセスは別の pid 名前空間に入り、呼び出しが終わると消えた。

そこで `grove.py run` と `role.py` は `tmux` の中で起動し、そのコマンドは昇格（sandbox の外での実行）の承認を得て実行する。すでに動いている tmux サーバーから `tmux new-session -d` で作ったセッションは起動元のシェルの環境変数を引き継がないため、`$SHELL -ic '...'` で包んでシェルの設定ファイル（`~/.bashrc` や `~/.zshrc`）を読ませる（2026-12-04 実測。`-e` は API キーがコマンドの引数に載るので使わない）。子を `agy` のゲートウェイ経由で回すときは、`AGY_LLM_GATEWAY_*` の変数をシェルの設定ファイルに書いておき、`$DIR` は空白を含まないパスにする。

```bash
# grove.py run の起動
tmux new-session -d -s "grove-<slug>" "$SHELL -ic 'cd ~/.codex/skills/grove-insight-cli && python3 scripts/grove.py run $DIR > $DIR/grove.out 2>&1'"

# role.py の起動
mkdir -p "$DIR/roles"
tmux new-session -d -s "role-<name>" "$SHELL -ic 'cd ~/.codex/skills/grove-insight-cli && python3 scripts/role.py $DIR <name> $DIR/synthesis/prompt_<name>.md --as fable --timeout-min 60 > $DIR/roles/<name>.out 2>&1'"
```

承認が取れない設定（`approval_policy` が `never`）では、ユーザーに同じコマンドを自分の端末で実行してもらう。作業場所 `~/research/grove-insight/<slug>` は Codex を `--add-dir ~/research` 付きで起動するか、`-C ~/research/grove-insight` で起動して書けるようにする。`grove.py status / tree / mark / add-fact` と検査のスクリプトは sandbox の中で実行してよい。

## 待ち方・節目操作・予算申告

- **役の完了待ち**: exec の 1 回の呼び出しは最長 30 分のため、`until` のループに 25 分の上限（`end=$((SECONDS+1500))`）を付け、節目か終了か上限まで待つ呼び出しを繰り返す。

```bash
end=$((SECONDS+1500))
until [ -f "$DIR/roles/<name>/status" ] || [ "$SECONDS" -ge "$end" ]; do sleep 30; done
```

- **節目の待ち方**: 上限で戻ったら `status.md` を確かめてループを繰り返す。`K` は次に待つ節目の番号で、節目を 1 つ処理するたびに 1 ずつ進める（1, 2, 3, ...）。

```bash
K=1; end=$((SECONDS+1500))
until [ -f "$DIR/ckpt/$K.md" ] || grep -q FINISHED "$DIR/status.md" 2>/dev/null || [ "$SECONDS" -ge "$end" ]; do sleep 60; done
```

- **理論の地図（手順 4）**: Fable の役を 1 体 `scripts/role.py --as fable` で起動する
- **config.json（手順 5）**: `role_backend` を `"claude-cli"`（`claude auth status` が通らなければ `"codex"`）にする
- **統合役の起動（節目手順 2）**: 統合役（Terra、`scripts/role.py`）を `tmux` で起動する
- **原文照合（節目手順 4）**: 本体がページを開いて原文と照らし（Codex の `web_search`、使えなければ V ノードで検索役に頼む）、`grove.py mark` でマークを付ける
- **予算の申告例（手順 7）**:
  「検索役 Luna（high）を最大 100 本・同時 8 本、統合と証拠の束に Terra（high）を節目ごとと枝ごと（ChatGPT サブスク枠）。理論の地図・論の設計・改訂と骨格・構成案に Fable を 2〜3 体、批判的監査と執筆に Opus 2 体、推敲と点検に Sonnet 2 体、要旨の検査に Haiku 1 体（Claude の役を `claude-cli` で回すと Claude の利用枠を使う。`codex` に替えると ChatGPT サブスク枠）。目安 2.5〜3 時間」
- **成果物の受け渡しと実績報告**: 成果物の絶対パスを返答に書き、終わったら実績（検索役の本数、トークン、所要時間、各役の回数と費用）を報告する

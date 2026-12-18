# アダプタ: Antigravity CLI (`agy`)

Antigravity CLI（`agy`）を本体にして `grove-insight-cli` を動かすときの環境変数と操作手順。

**検証状況の注記**: `agy` を本体にした対話の流れは実機で確かめていない（2026-12 時点、未検証）。子としての `agy` の起動（判定役、`role.py`、`--resume-from` を含む）は 2026-12-04 に agy 1.5.24（Linux、OpenRouter のゲートウェイ経由）で確かめた。共通コアとの違いは、役（Fable、Opus、Sonnet、Haiku）を `scripts/role.py`（`role_backend` の既定は `claude-cli`）で起動すること、`grove.py run` と `role.py` を `tmux` で起動して 20 分上限の `until` ループで待つこと、シェルのコマンド承認と `permissions.allow` の提案、ページ取得を `curl` で行うこと、子を `agy` で回すときの認証の扱い、成果物を絶対パスで渡すことである。

## ハーネスごとの操作

共有の `references/` にある記号と操作は、Antigravity CLI では次のとおりに読む。

| 項目 | Antigravity CLI での操作 |
|---|---|
| `{skill}` | `~/.gemini/config/skills/grove-insight-cli`（ワークスペースの `.agents/skills/grove-insight-cli`、または `grove-insight` として配置している場合は読み替え） |
| `{skills}` | `~/.gemini/config/skills` |
| 役の起動 | `scripts/role.py` を `tmux` の中で起動する。`role_backend` の既定は `claude-cli`、使えなければ `codex`、どちらも無ければ `agy`（`agy_models` で作者と監査を別のモデルにする） |
| 同じ文脈で続きを頼む | `scripts/role.py` に `--resume-from <前の name>` を付ける |
| コマンドの承認 | `agy` はシェルのコマンドに承認を求める。`python3`、`tmux`、`codex`、`claude` を毎回承認するか、ユーザーが `~/.gemini/antigravity-cli/settings.json` の `permissions.allow` に `command(python3)`、`command(tmux)`、`command(codex)`、`command(claude)` を足す（本体は設定を書き換えず、足す規則を提案する） |
| 長く走るプロセスの起動 | `grove.py run` と `role.py` は `tmux` の中で起動する（コマンドの待ち時間の上限が分からないため） |
| 背景の実行と待ち方 | `until` のループに 20 分の上限（`end=$((SECONDS+1200))`）を付けて節目・終了・上限まで待ち、上限に達したら繰り返す。役の完了は `roles/<name>/status` の出現で待つ |
| ページを開く | 承認を得て `curl` で取る（CLI のモデルには `read_url_content` が渡らない。2026-12-04、agy 1.5.24 で実測）。通常の使い方（Google アカウントのサインイン）では本体の `search_web` で検索できるが、OpenRouter などのゲートウェイ経由で使うときだけ `search_web` が動かない（同実測）。検索は検索役に任せる |
| 子を `agy` で回すときの認証 | ゲートウェイ経由（`AGY_LLM_GATEWAY_URL`、`AGY_LLM_GATEWAY_WIRE_PROTOCOL`、`AGY_LLM_GATEWAY_API_KEY`、`AGY_LLM_GATEWAY_TIER_PRO` など）なら、`grove.py` と `role.py` を起動するシェルに変数が入っていることを確かめる（`echo ${#AGY_LLM_GATEWAY_API_KEY}` が 0 でない）。通常の使い方（Google アカウントのサインイン）では `agy` は付属の `search_web` で検索できるが、OpenRouter などのゲートウェイ経由で使うときだけ `search_web` が動かず（2026-12-04、agy 1.5.24 で実測）、検索役には使えない。ゲートウェイ経由の `agy` は判定役（`judge_worker`）と役（`role_backend` / `roles`）に使える（同実測） |
| 成果物を渡す | 成果物の絶対パスを返答に書く |

## 役割とハーネス切り替えの既定値

- **役（Fable / Opus / Sonnet / Haiku）**: すべて `scripts/role.py` で起動する（`scripts/role.py --as fable`、`scripts/role.py --as opus`、`scripts/role.py --as sonnet`、`scripts/role.py --as haiku`）。`config.json` の `role_backend` を既定の `claude-cli`（`claude auth status` が通れば）に設定し、使えなければ `codex`、どちらも無ければ `agy`（`agy_models` で作者と監査を別のモデルにする）にする
- **検索役（`worker`）の切り替え順**: `codex` が既定。使えなければ `claude-cli`（`claude -p`、既定は Haiku）に切り替える。`agy` はユーザーの指示があるときだけ使い、既定の切り替え先にはしない（Codex も Claude Code も使えないときは、ユーザーに `agy` を検索役にしてよいかを尋ねる）
- **実行記録**: 各役のハーネス・解決後のモデル・出力のパスは `docs/agents.md` に 1 行ずつ書く

## 長く走るプロセスの起動と待ち方

コマンドの待ち時間の上限が分からないため、`grove.py run` と `role.py` は `tmux` の中で起動する。すでに動いている tmux サーバーから `tmux new-session -d` で作ったセッションは起動元のシェルの環境変数を引き継がないため、`$SHELL -ic '...'` で包んでシェルの設定ファイル（`~/.bashrc` や `~/.zshrc`）を読ませる（2026-12-04 実測。`-e` は API キーがコマンドの引数に載るので使わない）。子を `agy` のゲートウェイ経由で回すときは、`AGY_LLM_GATEWAY_*` の変数をシェルの設定ファイルに書いておき、`$DIR` は空白を含まないパスにする。

```bash
# grove.py run の起動
tmux new-session -d -s "grove-<slug>" "$SHELL -ic 'cd ~/.gemini/config/skills/grove-insight-cli && python3 scripts/grove.py run $DIR > $DIR/grove.out 2>&1'"

# role.py の起動
mkdir -p "$DIR/roles"
tmux new-session -d -s "role-<name>" "$SHELL -ic 'cd ~/.gemini/config/skills/grove-insight-cli && python3 scripts/role.py $DIR <name> $DIR/synthesis/prompt_<name>.md --as fable --timeout-min 60 > $DIR/roles/<name>.out 2>&1'"
```

- **役の完了待ち**: `until` のループに 20 分の上限（`end=$((SECONDS+1200))`）を付け、節目か終了か上限まで待つ呼び出しを繰り返す（`agy` は pid の名前空間を分けないので、`roles/<name>/pid` があれば `kill -0` での生存確認を足してもよい）。

```bash
end=$((SECONDS+1200))
until [ -f "$DIR/roles/<name>/status" ] || [ "$SECONDS" -ge "$end" ]; do sleep 30; done
```

- **節目の待ち方**: 20 分の上限（`end=$((SECONDS+1200))`）を付けた `until` のループで、節目か終了か上限まで待つ。上限で戻ったら `status.md` を確かめてループを繰り返す。`K` は次に待つ節目の番号で、節目を 1 つ処理するたびに 1 ずつ進める（1, 2, 3, ...）。

```bash
K=1; end=$((SECONDS+1200))
until [ -f "$DIR/ckpt/$K.md" ] || grep -q FINISHED "$DIR/status.md" 2>/dev/null || ! tmux has-session -t "grove-<slug>" 2>/dev/null || [ "$SECONDS" -ge "$end" ]; do sleep 60; done
```

## 節目操作・予算申告・実績報告

- **理論の地図（手順 4）**: Fable の役（`scripts/role.py --as fable`）を 1 体起動する
- **config.json（手順 5）**: `role_backend` は `claude-cli`（使えなければ `codex`、どちらも無ければ `agy`）にする
- **統合役の起動（節目手順 2）**: 統合役（Terra、`scripts/role.py`）を `tmux` で起動する
- **原文照合（節目手順 4）**: 本体が承認を得て `curl` で原文を取得して照らし（CLI のモデルには `read_url_content` が渡らない。通常のサインインでは本体の `search_web` が使えるが、ゲートウェイ経由では動かない）、`grove.py mark` でマークを付ける
- **予算の申告例（手順 7）**:
  「検索役 Luna（high）を最大 100 本・同時 8 本、統合と証拠の束に Terra（high）を節目ごとと枝ごと（ChatGPT サブスク枠）。理論の地図・論の設計・改訂と骨格・構成案に Fable を 2〜3 体、批判的監査と執筆に Opus 2 体、推敲と点検に Sonnet 2 体、要旨の検査に Haiku 1 体（`claude-cli` で回すため Claude の利用枠）。目安 2.5〜3 時間」
- **成果物の受け渡しと実績報告**: 成果物の絶対パスを返答に書き、終わったら実績（検索役の本数、トークン、所要時間、各役の起動数）を報告する

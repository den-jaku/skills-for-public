# skills-for-public

機密性のない汎用ナレッジや手順を Agent Skills 形式でまとめた公開リポジトリです。

## 構成

```text
skills-for-public/
├── README.md
├── .gitignore
└── skills/
    ├── grove-insight-app/
    │   └── SKILL.md
    ├── grove-insight-cli/
    │   └── SKILL.md
    ├── grove-search/
    │   └── SKILL.md
    ├── windows-pc-safe-optimizer/
    │   └── SKILL.md
    └── x-public-post-reader/
        └── SKILL.md
```

## 収録スキル

| スキル名 | 概要 | パス |
| :--- | :--- | :--- |
| `grove-insight-app` | アプリ・チャット環境（Gemini App / ChatGPT / Muse / Microsoft 365 Copilot / Grok Bot）向けの汎用ディープリサーチ。環境別アダプタで遅延ロードし、問いの木・抽象化・反証監査で一本の論を組む軽量構成（スクリプトなし）（出典: [foxn2000/grove-deep-research](https://github.com/foxn2000/grove-deep-research), MIT） | [`skills/grove-insight-app/SKILL.md`](skills/grove-insight-app/SKILL.md) |
| `grove-insight-cli` | CLI エージェント環境（Claude Code / Codex / Antigravity CLI）向けの汎用ディープリサーチ。AB-MCTS 的な問いの木探索スクリプト・8 本のリファレンス・3 環境アダプタを同梱（出典: [foxn2000/grove-deep-research](https://github.com/foxn2000/grove-deep-research), MIT） | [`skills/grove-insight-cli/SKILL.md`](skills/grove-insight-cli/SKILL.md) |
| `grove-search` | 一次資料の所在を逆算して数周で掘り直す汎用リサーチスキル（CLI 3 環境＋アプリ 5 環境の計 8 アダプタ対応）（出典: [foxn2000/grove-deep-research](https://github.com/foxn2000/grove-deep-research), MIT） | [`skills/grove-search/SKILL.md`](skills/grove-search/SKILL.md) |
| `windows-pc-safe-optimizer` | Windows PC を安全な範囲で総合診断・最適化する2段階ワークフロー（読み取り専用6項目診断 -> 承認 -> バックアップ付き適用 & Before/After 比較） | [`skills/windows-pc-safe-optimizer/SKILL.md`](skills/windows-pc-safe-optimizer/SKILL.md) |
| `x-public-post-reader` | X (Twitter) の公開ポストを API キー・ログイン不要かつ無料で読む 3 段階フォールバック構成（FxTwitter -> vxTwitter -> 公式 oEmbed） | [`skills/x-public-post-reader/SKILL.md`](skills/x-public-post-reader/SKILL.md) |

## 新しいスキルの追加方法

1. `skills/<kebab-case-name>/SKILL.md` を作成します（必要に応じて `scripts/` や `references/` を同梱）。
2. `SKILL.md` の先頭に YAML フロントマター（`name`, `description`）を記載します。
3. この `README.md` の「収録スキル」テーブルに追記します。

## 公開ルール

- API キー、認証情報、個人情報、社外秘・非公開 URL は含めないこと。

# Claude Code disallowed-tools Skill テンプレート集

Claude Code **v2.1.152** で追加された `disallowed-tools` フロントマターを使った、最小権限設計の SKILL.md テンプレート集です。

## 概要

`disallowed-tools` を SKILL.md に記述することで、そのスキル実行中だけ特定ツールへのアクセスをブロックできます。

```yaml
---
name: my-skill
disallowed-tools:
  - Write
  - Bash
---
```

## 5パターン一覧

| ファイル | パターン | ブロック対象 | 用途 |
|----------|----------|-------------|------|
| `tmpl-readonly--SKILL.md` | 読み取り専用 | Write / Edit / Bash / WebSearch / WebFetch | 監査・調査 |
| `tmpl-webresearch--SKILL.md` | Web調査専用 | Write / Edit / Bash | 外部情報収集 |
| `tmpl-localwork--SKILL.md` | ローカル限定 | WebSearch / WebFetch | 外部通信なしの作業 |
| `tmpl-reporter--SKILL.md` | レポート出力 | Bash / WebSearch / WebFetch | ファイル読み書きのみ |
| `tmpl-sandbox--SKILL.md` | 完全サンドボックス | Write / Edit / Bash / WebSearch / WebFetch | 最も厳格な制限 |

## 使い方

1. `.claude/skills/<name>/SKILL.md` にコピー
2. `name:` フィールドを任意の名前に変更（ハイフン1つ推奨）
3. Claude Code で `/reload-skills` を実行
4. `/your-skill-name` で呼び出す

## 注意事項

- `disallowed-tools` は **スキル呼び出し中のみ** 有効（通常操作には影響なし）
- スキルを **ユーザーが新しいターンの先頭で** `/skill-name` と入力した場合のみ有効
- アシスタント処理中に送信した slash command には適用されない
- 動作確認: Claude Code v2.1.152 + VSCode Extension (2026-05-28)

## ライセンス

MIT

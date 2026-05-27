---
name: tmpl-reporter
description: Pattern4 レポート出力スキル。Read/Write を許可。Bash/WebSearch/WebFetch をブロック。ファイル読み書きのみ。
disallowed-tools:
  - Bash
  - WebSearch
  - WebFetch
---

# Pattern 4: レポート出力 (reporter)

許可: Read / Write / Edit / Glob / Grep / TodoWrite
ブロック: Bash / WebSearch / WebFetch

## 使用例

ファイルの読み取りとレポート出力（Write）のみ許可します。
シェルコマンドや外部通信が発生しないため、
安全なレポート生成・ドキュメント作成スキルに適しています。

## 動作確認 (コピー後に実行)

1. 任意のファイルを Read で読む（成功するはず）
2. 任意のファイルに Write で書き込む（成功するはず）
3. Bash でコマンドを実行しようとする（ブロックされるはず）

```
[確認結果]
- Read: 成功 / 失敗
- Write: 成功 / 失敗
- Bash: ブロックされた / 通過した
- 判定: PASS / FAIL
```

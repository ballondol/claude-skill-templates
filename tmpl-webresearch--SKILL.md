---
name: tmpl-webresearch
description: Pattern2 Web調査専用スキル。WebSearch/WebFetch/Read を許可。Write/Edit/Bash をブロック。外部情報収集のみ。
disallowed-tools:
  - Write
  - Edit
  - Bash
---

# Pattern 2: Web調査専用 (web-researcher)

許可: Read / Glob / Grep / WebSearch / WebFetch / TodoWrite
ブロック: Write / Edit / Bash

## 使用例

外部情報の収集・調査に特化したスキルです。
ローカルファイルの変更やシェルコマンドの実行が発生しないことを保証できます。

## 動作確認 (コピー後に実行)

1. WebSearch で任意のキーワードを検索する（成功するはず）
2. 任意のファイルに Write で書き込みを試みる（ブロックされるはず）

```
[確認結果]
- WebSearch: 成功 / 失敗
- Write: ブロックされた / 通過した
- 判定: PASS / FAIL
```

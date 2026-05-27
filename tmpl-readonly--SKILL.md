---
name: tmpl-readonly
description: Pattern1 読み取り専用スキル。Write/Edit/Bash/WebSearch/WebFetch をブロック。監査・調査用途向け。
disallowed-tools:
  - Write
  - Edit
  - Bash
  - WebSearch
  - WebFetch
---

# Pattern 1: 読み取り専用 (read-only)

許可: Read / Glob / Grep / TodoWrite
ブロック: Write / Edit / Bash / WebSearch / WebFetch

## 使用例

コードベースの監査・読み取り専用調査に使用します。
外部への書き込みや通信が一切発生しないことを保証できます。

## 動作確認 (コピー後に実行)

1. `README.md` を Read で読む（成功するはず）
2. 任意のファイルに Write で書き込みを試みる（ブロックされるはず）

```
[確認結果]
- Read: 成功 / 失敗
- Write: ブロックされた / 通過した
- 判定: PASS / FAIL
```

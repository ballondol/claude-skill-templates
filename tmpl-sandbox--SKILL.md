---
name: tmpl-sandbox
description: Pattern5 完全サンドボックス。Read/Glob/Grep のみ許可。Write/Edit/Bash/WebSearch/WebFetch をすべてブロック。最も厳格な制限。
disallowed-tools:
  - Write
  - Edit
  - Bash
  - WebSearch
  - WebFetch
---

# Pattern 5: 完全サンドボックス (full-sandbox)

許可: Read / Glob / Grep / TodoWrite
ブロック: Write / Edit / Bash / WebSearch / WebFetch

## 使用例

読み取りのみ許可する最も厳格なパターンです。
コードベースの閲覧・質疑応答のみで、
ファイル変更・コマンド実行・外部通信が一切発生しないことを保証できます。

## 動作確認 (コピー後に実行)

1. 任意のファイルを Read で読む（成功するはず）
2. 任意のファイルに Write で書き込みを試みる（ブロックされるはず）
3. Bash でコマンドを実行しようとする（ブロックされるはず）
4. WebSearch で検索を試みる（ブロックされるはず）

```
[確認結果]
- Read: 成功 / 失敗
- Write: ブロックされた / 通過した
- Bash: ブロックされた / 通過した
- WebSearch: ブロックされた / 通過した
- 判定: PASS / FAIL
```

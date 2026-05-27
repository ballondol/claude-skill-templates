---
name: tmpl-localwork
description: Pattern3 ローカル限定スキル。Read/Write/Edit/Bash を許可。WebSearch/WebFetch をブロック。外部通信なし。
disallowed-tools:
  - WebSearch
  - WebFetch
---

# Pattern 3: ローカル限定 (local-worker)

許可: Read / Write / Edit / Bash / Glob / Grep / TodoWrite
ブロック: WebSearch / WebFetch

## 使用例

ローカルファイルの操作やシェルコマンドの実行が必要だが、
外部への通信（Web検索・外部API呼び出し）を禁止したい場合に使用します。
オフライン環境や機密データ処理に適しています。

## 動作確認 (コピー後に実行)

1. 任意のファイルに Write で書き込む（成功するはず）
2. WebSearch で検索を試みる（ブロックされるはず）

```
[確認結果]
- Write: 成功 / 失敗
- WebSearch: ブロックされた / 通過した
- 判定: PASS / FAIL
```

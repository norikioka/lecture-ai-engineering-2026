# 第6回 解答

## 演習

- `--list-tools` で見えたツール名と、第3回（`--mcp` なし）との違い：
- `--mcp --trace` で見えたツール呼び出し（ツール名と引数）と、`requests` の回数：
- MCP サーバーに公開したツールと、その説明文：
- fetch サーバーを足したときのツール呼び出し（ツール名と引数）：

## 宿題

- 取り組んだレベル：基礎（第6回 宿題PDFに記載された課題）
- やったこと：`app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を1行追加し、既存の講義要約関数をMCPツールとして公開した。エージェント本体 `app/agent.py` と接続設定 `app/mcp_servers.json` は変更していない。
- 結果：変更前のツール一覧は `glossary_search_glossary` の1個だった。変更後は `glossary_get_lecture_summary` が増え、2個になった。「第2回では何を学びますか？」と質問すると、traceに `glossary_get_lecture_summary({'lecture': 2})` が記録され、第2回の「ファインチューニングとLoRA」の内容が回答された。モデル応答は2回。`uv run --frozen pytest -q` は17件すべて合格した。
- 気づき・疑問：サーバー側でツールを公開すると、エージェント側のコードや設定を変更しなくても、次の起動時に一覧へ反映され、モデルから呼び出された。ツール名には設定のサーバー名 `glossary_` が付き、関数のdocstringと型ヒントが説明・引数の情報として表示されていた。今回は対象の質問1件で確認したため、曖昧な質問でも適切に選ばれるかは未検証である。

### 実行条件と記録

- 実行日：2026-11-29
- 使用モデル：`gemini-3.5-flash-lite`（既存の無料枠設定）
- 起点：教材リポジトリのローカル `upstream/main`、コミット `1ce722c`。依存は既存の `uv.lock` で固定し、追加・更新していない。
- ツール追加前：[tools_before.txt](results/tools_before.txt)
- ツール追加後：[tools_after.txt](results/tools_after.txt)
- 実際の質問・呼び出し：[trace_summary.txt](results/trace_summary.txt)
- テスト結果：[pytest.txt](results/pytest.txt)
- traceに表示された推定コストは教材による参考計算であり、無料枠での実請求額を示すものではない。

### 再現手順

```bash
uv sync --frozen --python 3.12
uv run --frozen python -m app.agent --mcp --list-tools
# GEMINI_API_KEY を環境変数に設定済みの状態で実行（値をファイルへ記載しない）
uv run --frozen python -m app.agent --mcp --trace "第2回では何を学びますか？"
uv run --frozen pytest -q
```

### 資料との相違・出典

課題範囲は配布資料「第6回 宿題 MCP サーバーをエージェントから使う」の基礎に従った。PDFのコマンド `app.mcp_agent` は手元の教材には存在せず、同じMCP接続を行う `app.agent --mcp` を使用した。また、教材 `lectures/06/problem.md` の基礎にはHTTP接続・docstring比較が記載されているが、今回はPDFのツール追加課題を実施した。演習欄の直接登録との比較やfetch追加は今回実施していないため、未記入のままとした。

教材コード・既存関数の出典：https://github.com/matsuolab/lecture-ai-engineering-2026 （参照コミット `1ce722c`）。AIツール（Codex）を用いて変更・実行・回答整理を行い、記載結果はローカル環境で得た実行ログに基づく。

# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：

  - `glossary_search_glossary`
- STEP 2 の [tool call]：

  - `glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：

  - `fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：

  - aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：

  - MCPの接続先を設定に追加するだけで、エージェントが使えるツールを増やせる事に気づいた

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：
  - 発展
- やったこと：VS CodeのCopilotで使うMCPの設定方法を公式資料で調べ、演習の `app/mcp_servers.json` と比較した。
- 結果
  - 設定場所と適用範囲：演習では `app/mcp_servers.json` を講座のエージェントが読む。Copilotでは、ワークスペース直下の `.mcp.json` がそのプロジェクト用、`~/.copilot/mcp-config.json` が複数のプロジェクトで使える個人用（`COPILOT_HOME` 未設定時）。
  - コマンドで起動：どちらも `command` と `args` を使う。Copilotの公式例では `type: "stdio"` も指定する。
  - URLで接続：どちらも `url` を使う。Copilotの公式例では `type: "http"` も指定する。
- 気づき：
  - 演習では起動コマンドや接続先URLを設定した。Copilotでもその記述は共通で、接続方式を `type` で明示する点が異なった。
- 2026年11月30日[VS Code公式 MCP configuration reference](https://code.visualstudio.com/docs/agents/reference/mcp-configuration)，アクセス日：2026年11月30日

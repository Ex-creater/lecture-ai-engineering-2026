# 第6回 解答

## 演習

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch`({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：
  - aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
  - aws_aws___search_documentation({'search_phrase': 'Using versioning in S3 buckets', 'topics': ['general']})
  - glossary_search_glossary({'query': 'S3'})

- 気づき・疑問：1つの質問に対して、エージェントがAWSの文書検索と講座の用語集を使い分ける様子を確認できた。用語集にはS3がなかったことから、ツールが使えるだけで必要な情報が必ず得られるわけではないと感じた。ほしい情報や解がないツールを使っても得られるものは無いので、ツールを選択後に複数回確認することが大切だと思った。

## 宿題

- 取り組んだレベル：発展
- やったこと：使用しているCodexのMCP設定をOpenAI公式文書で調べ、演習の app/mcp_servers.json と比較。
- 調査日：2026年11月29日
- 調査対象：ローカルのCodexクライアント。Codex CLIを中心に設定形式と有効範囲を調べた。
- 参照したOpenAI公式文書：https://developers.openai.com/codex/mcp/
- 結果：

| 項目 | 演習 | Codex |
|---|---|---|
| 設定場所 | app/mcp_servers.json にJSON形式で記述 | 共通設定は ~/.codex/config.toml。<br>プロジェクト用はリポジトリの .codex/config.toml。TOML形式で記述 |
| コマンド | mcpServers内にcommandとargs。用語集はuv run python -m app.mcp_server | [mcp_servers.glossary] の表にcommandとargs。<br>CLIでは codex mcp add 名前 -- コマンド で登録できる |
| 接続 | urlに接続先を記述 | [mcp_servers.名前] にurlを記述。CLIでは codex mcp add 名前 --url 接続先。Streamable HTTPに対応 |
| 有効範囲 | 演習エージェントが読み込む設定ファイルの範囲 | 共通設定は同じCodex環境で利用。プロジェクト設定は信頼済みの場合に読み込まれ、共通設定より優先される。<br>同じホストのCLIとIDE拡張は設定を共有する |

- 気づき・疑問：演習とCodexは、手元のプロセスをcommandとargsで起動し、外部のサーバーにはurlで接続する点が共通している。一方、JSONとTOMLで書き方が異なり、定義名もmcpServersとmcp_serversで異なる。設定を移すときは、書式と有効範囲の両方を確認する必要がある。
- セキュリティ上の考察：MCPサーバーに接続するときは、接続先だけでなく、ツールが資料の読み取りやファイルの変更など、どの操作を行えるかを確認する。
- 確認範囲：OpenAI公式文書と演習設定を比較した。演習ではMCPサーバーへの接続とツール呼び出しを実行した。<br>Codexの設定については、新たなサーバーの登録や接続を実施していない。

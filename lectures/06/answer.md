# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：MCP経由は `glossary_search_glossary`。従来のエージェントは `search_materials` と `make_quiz`。
- STEP 2 の [tool call]：

```text
[tool call]   glossary_search_glossary({'query': '3レベル'})
```

- STEP 3 の [tool call]：

```text
[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
```

- STEP 4 の [tool call]：

```text
[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
[tool call]   aws_aws___search_documentation({'search_phrase': 'Using versioning in S3 buckets', 'topics': ['general', 'reference_documentation']})
```

- 気づき・疑問：設定ファイルにサーバーを追加するだけで、使えるツールが1個から2個、7個へ増えた。用語集とfetchは手元で起動し、AWSにはURLで接続する違いを確認できた。AWSの検索では、日本語で検索した後に英語で検索し直す動きもtraceで分かった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：Codexの公式ドキュメントでMCPサーバーの設定方法を調べ、演習の `app/mcp_servers.json` と比較した。手元でも `codex --version`、`codex mcp --help`、`codex mcp add --help` を実行し、登録方法の説明を確認した。
- 調査日：2026年11月30日。手元のCLIは `codex-cli 0.171.0-alpha.13.2`。
- 結果：設定を書く場所・起動方法・URL接続・有効範囲を、次のように整理した。

| 比較項目 | 演習の設定 | Codexの設定 |
|---|---|---|
| 設定を書く場所 | `app/mcp_servers.json`。JSONの `mcpServers` に記載 | 標準は `~/.codex/config.toml`。プロジェクト専用なら、その中の `.codex/config.toml`。TOMLの `[mcp_servers.名前]` に記載 |
| コマンドで起動 | `"command": "uvx"` と `"args": [...]` | `command = "uvx"` と `args = [...]` |
| URLで接続 | `"url": "https://knowledge-mcp.global.api.aws"` | `url = "https://knowledge-mcp.global.api.aws"` |
| 有効になる範囲 | このファイルを読む演習用エージェント | ユーザー設定は複数プロジェクトに共通。プロジェクト設定はその範囲で優先され、信頼したプロジェクトでのみ読み込まれる |

設定方法は [MCPの公式説明](https://learn.chatgpt.com/docs/extend/mcp?surface=cli)、適用範囲は [Config basics](https://learn.chatgpt.com/docs/config-file/config-basic) で確認した。同じCodexホストのデスクトップアプリ・CLI・IDE拡張では、MCP設定を共有できる。

演習のfetchとAWSをCodex用に書くと、次の形になる。これは記述例で、今回はCodexへの登録・接続は実行していない。

```toml
[mcp_servers.fetch]
command = "uvx"
args = ["mcp-server-fetch==2026.11.11", "--no-readability-js"]

[mcp_servers.aws]
url = "https://knowledge-mcp.global.api.aws"
```

CLIからユーザー設定へ登録する例も、ヘルプの書式と照合した。次の2コマンドは未実行。

```powershell
codex mcp add fetch -- uvx mcp-server-fetch==2026.11.11 --no-readability-js
codex mcp add aws --url https://knowledge-mcp.global.api.aws
```

- 気づき・疑問：MCPの通信方法は共通でも、設定ファイルの形式や置き場所はアプリごとに異なると分かった。接続先だけでなく、全プロジェクトで使うか、特定のプロジェクトだけで使うかも考えて設定したい。

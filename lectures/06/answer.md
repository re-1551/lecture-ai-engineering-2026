# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：`glossary_search_glossary`
- STEP 2 の [tool call]：`glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：`fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：`aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview'})`
- 気づき・疑問：
  - `fetch_fetch` の説明文には「元々はインターネットに接続できず、断るよう指示されていたが、このツールで接続できるようになった」という一文があった。サーバー作者が書いた文章が、そのままモデルへの指示として渡る。提供元を確かめてから MCP サーバーを足す必要があることが、具体的に分かった。
  - ツールが 1 個から 7 個に増えると、モデルに渡すツールの定義も増える。AWS のツールは説明文が特に長い。入力トークンは STEP 2 で 5,383、ページ本文を読んだ STEP 3 で 10,298 だった。サーバーを足すほど、そのツールを使わない質問でも入力のコストが増えるのではないかと思った。
  - STEP 3 では `fetch_fetch` のあとに、頼んでいない `glossary_search_glossary({'query': 'MCP'})` も呼ばれ、回答に「関連回：第3回、第6回」が付いた。STEP 4 では、日本語の質問が英語で検索されていた。どのツールを呼ぶかも、どんな引数を渡すかも、モデルが決めていることを確かめられた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：
  - 対象ソフトウェアとして Claude Code を選び、公式ドキュメントで MCP サーバーの設定方法を調査した（調査日：2026年11月30日、参照 URL：<https://code.claude.com/docs/en/mcp>）。
  - 公式仕様を実験で確かめるため、以下の 2 通りの実験を行った。本リポジトリの `.mcp.json` やユーザー設定を汚さないよう、実験は作業用の一時ディレクトリで行った。
    1. `claude mcp add --scope project --transport stdio glossary ...` および `claude mcp add --scope project --transport http aws https://knowledge-mcp.global.api.aws` を実行し、生成された `.mcp.json` と `claude mcp get` の出力を確認した。
    2. 演習で作成した `app/mcp_servers.json` をそのまま `.mcp.json` としてコピーし、`claude mcp get aws` / `claude mcp get glossary` で Claude Code がどう解釈するかを検証した。
  - Claude Code、Antigravity、Codex の公式ドキュメントを読み、プロジェクト単位の MCP 設定ファイルと、`stdio`・Streamable HTTP の書き方を比較した。
- 結果：
  - 演習 `app/mcp_servers.json` との比較表

    | 比較項目                  | 演習（`app/mcp_servers.json`）                                                     | Claude Code（公式ドキュメント + 実機確認）                                                                                                                                                                          |
    | --------------------- | ------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
    | 設定を書く場所（ファイル・コマンド）    | `app/mcp_servers.json` を直接編集（`mcpServers` キー配下に記述）                             | コマンド：`claude mcp add` / `claude mcp add-json`<br>ファイル：プロジェクトルートの `.mcp.json`（`project` スコープ）、または `~/.claude.json`（`local` / `user` スコープ）                                                              |
    | コマンドで起動する書き方（`stdio`） | `"command"` と `"args"` を記述（`"type"` フィールドなし）                                   | コマンド：`claude mcp add [--transport stdio] <name> [--env KEY=VAL] -- <command> [args...]`<br>JSON：`{"type": "stdio", "command": "...", "args": [...], "env": {...}}`（`"type"` 省略時は既定で `stdio` と解釈される）   |
    | URL で接続する書き方（リモート）    | `"url": "https://..."` のみ記述（`app/mcp_agent.py` が `"url" in spec` で HTTP 接続と判定） | コマンド：`claude mcp add --transport http <name> <url>`（SSE は `--transport sse`、WebSocket は `claude mcp add-json` で `"type": "ws"`）<br>JSON：`{"type": "http", "url": "https://..."}`（**`"type"` の明記が必須**） |
    | 有効になる範囲（スコープ）         | このリポジトリの `app/mcp_agent.py` 専用で、範囲は 1 つだけ                                            | `--scope` で 3 段階に切り替え可能：<br>・`local`（既定）：現在のプロジェクトのみ（`~/.claude.json` に保存、非共有）<br>・`project`：現在のプロジェクトのみ（`.mcp.json` に保存、Git 等でチーム共有）<br>・`user`：全プロジェクト共通（`~/.claude.json` に保存、非共有）                  |

  - 実験結果
    1. `claude mcp add --scope project` で `glossary`（`stdio`）と `aws`（`http`）を登録すると、`.mcp.json` に `"type": "stdio"` / `"type": "http"` を含む JSON が生成され、`claude mcp get glossary` / `claude mcp get aws` のいずれも `Scope: Project config (shared via .mcp.json)` として正しく認識された。対話セッションで使うには承認が必要で、`Status: ⏸ Pending approval` と表示された。
    2. `app/mcp_servers.json` をそのまま `.mcp.json` にコピーして検証したところ、`"type"` を持たない `glossary`（`"command": "uv"`）は `Type: stdio` として認識された一方、`"type"` を持たず `"url"` だけを持つ `aws` は `No MCP server named "aws"` となり認識されなかった。公式ドキュメントの「`type` を省略すると `stdio` として読まれるため、`url` 指定時は `"type": "http"` 等の補完が必要」という仕様を実機で確認できた。
  - ハーネス別の MCP 設定。`stdio` は演習の `glossary`、Streamable HTTP は `aws` に対応する。ファイルのパスはプロジェクトルートからの相対パス。

    | ハーネス        | プロジェクトの設定ファイル                               | `stdio`                                    | Streamable HTTP          | 公式資料                                                              |
    | ----------- | ------------------------------------------- | ------------------------------------------ | ------------------------ | ----------------------------------------------------------------- |
    | Claude Code | `.mcp.json` の `mcpServers`                  | `command` と `args`（`"type": "stdio"` は省略可） | `"type": "http"` と `url` | [Claude Code](https://code.claude.com/docs/en/mcp#project-scope)  |
    | Antigravity | `.agents/mcp_config.json` の `mcpServers`    | `command` と `args`                         | `serverUrl`              | [Google Antigravity](https://antigravity.google/docs/mcp?tab=ide) |
    | Codex       | `.codex/config.toml` の `[mcp_servers.<名前>]` | `command` と `args`                         | `url`                    | [OpenAI](https://learn.chatgpt.com/docs/extend/mcp?surface=cli)   |

- 気づき・疑問：
  - `mcpServers` という JSON の外枠は演習の `app/mcp_servers.json` と Claude Code の `.mcp.json` で共通している。一方で、リモート接続で `"type"` が要るかどうかや、プロジェクトで共有した `.mcp.json` のサーバーを初めて使う前に承認を求めるセキュリティ設計など、実運用のツールならではの仕組みの違いがあることが分かった。
  - `.mcp.json` では `${VAR}` 形式の環境変数展開もサポートされており、チームで共有するファイルに API キーを直書きせずに済む設計になっている点も実用的だと感じた。
  - MCP は共通規格であるにもかかわらず、ハーネスによって設定形式や設定ファイルが異なる点が印象に残った。各ハーネスが独自の設計方針で開発されていることが、こうした設定方法の違いにつながっているのではないかと考えた。

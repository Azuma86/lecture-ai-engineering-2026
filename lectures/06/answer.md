# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：

  - `app.agent --list-tools`：`search_materials`、`make_quiz`
  - `app.mcp_agent --list-tools`：`glossary_search_glossary`

  どちらの一覧にも、ツールの名前、説明文、引数の型が表示された。`glossary_search_glossary` の `glossary` は設定上のサーバー名で、`search_glossary` は公開した関数名。引数 `query` は文字列だった。

- STEP 2 の [tool call]：

  > AIE2026の講座の宿題にある「3レベル」とは何ですか？

  ```text
  [tool call]   glossary_search_glossary({'query': '3レベル'})
  ```

  `[tool return]` に用語集の「宿題の3レベル」が出た。モデルは、基礎（講義内容の確認）、実装（自分でコードを書く）、発展（調査や試行）のどれか1つに取り組めば完了すると回答した。`[usage]` のモデル応答は2回だった。

- STEP 3 の [tool call]：

  > https://modelcontextprotocol.io/ の冒頭を日本語で3行に要約して

  ```text
  [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
  ```

  `uvx` で起動した Fetch MCP サーバーの `fetch_fetch` が一覧に追加された。公式サイトの本文を取得し、モデルは、MCPがAIアプリと外部のデータやツールをつなぐ公開規格であり、接続方法を共通化して開発時の統合の手間を減らすと、3行で要約した。[MCP 公式サイト](https://modelcontextprotocol.io/)

- STEP 4 の [tool call]：

  > AWSのドキュメントを検索して、Amazon S3 のバージョニングを2行で説明して

  ```text
  [tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview'})
  ```

  AWS Knowledge MCP に URL で接続し、`aws_` で始まる5個のツールが追加された。検索結果の1件目は `Amazon S3 FAQs` だった。モデルは、同じオブジェクトの複数世代を保持できることと、削除時に削除マーカーが追加されることを2行で説明した。バージョンIDを指定しない通常の削除では、削除前のバージョンが保持されていれば復元できる。[Amazon S3 ユーザーガイド](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)

- 気づき・疑問：

  `command` でローカル起動する用語集と Fetch、`url` で接続する AWS Knowledge のどちらも、モデルには名前・説明文・引数を持つツールとして渡った。設定上のサーバー名が接頭辞になるので、ログから呼び出し先を特定できた。

  指定版の Fetch はモデルからの取得で `robots.txt` を確認し、非公開アドレスへのアクセスを既定で拒否する。AWS Knowledge は AWS が運用するサーバーで、実行ログの `search_phrase` にある検索語が AWS に渡る。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展

  発展（Claude Code）

- やったこと：

  2026年11月29日に Claude Code の公式ドキュメントを読み、CLI と JSON による MCP サーバーの設定方法を、演習の `app/mcp_servers.json` と比較した。[Claude Code 公式ドキュメント「Connect Claude Code to tools via MCP」](https://code.claude.com/docs/en/mcp)

- 結果：

  | 調べること | 見るところ | Claude Code | 演習の `app/mcp_servers.json` |
  | --- | --- | --- | --- |
  | 設定を書く場所 | ファイルの名前と置き場所（または、登録するコマンド） | `claude mcp add` で登録する。プロジェクトで共有する設定はリポジトリ直下の `.mcp.json`、個人用の設定はホームディレクトリの `~/.claude.json` に保存される。 | `app/mcp_agent.py` が同じディレクトリにある `app/mcp_servers.json` を読む。 |
  | コマンドで起動する書き方 | 演習の `"command"` にあたる部分 | CLI では `--transport stdio` を指定し、サーバーを起動するコマンドと引数を `--` の後ろに置く。JSON では `mcpServers` の下に `command` と `args` を書く。`type` の既定値は `stdio`。 | `glossary` と `fetch` を `command` と `args` で設定し、標準入出力で接続する。 |
  | URL で接続する書き方 | 演習の `"url"` にあたる部分 | Streamable HTTP の場合、CLI では `--transport http` を指定する。JSON では `url` に加えて `"type": "http"` を書く。 | `aws` に `url` を書くと、クライアントが Streamable HTTP として扱う。 |
  | 有効になる範囲 | そのプロジェクトだけか、すべてのプロジェクトか | `local`（既定）は自分の現在のプロジェクトのみ。`project` は現在のプロジェクトで、`.mcp.json` をバージョン管理すればチームと共有できる。`user` は同じ端末の自分の全プロジェクト。 | このリポジトリの `app/mcp_agent.py` が設定を使う。 |

  演習の用語集と AWS Knowledge をプロジェクト単位で登録する CLI の例。リポジトリ直下で実行する想定で、`--scope project` を指定すると Claude Code が `.mcp.json` を作成または更新する。[サーバーの登録方法](https://code.claude.com/docs/en/mcp#installing-mcp-servers)、[設定の有効範囲](https://code.claude.com/docs/en/mcp#mcp-installation-scopes)

  ```bash
  claude mcp add --transport stdio --scope project glossary -- uv run python -m app.mcp_server
  claude mcp add --transport http --scope project aws https://knowledge-mcp.global.api.aws
  ```

  演習の3サーバーを手書きで移す場合の `.mcp.json` の例。`glossary` と `fetch` の `command`・`args` は演習と同じで、`aws` には `type` を追加する。[他のクライアントの設定を使う方法](https://code.claude.com/docs/en/mcp#add-a-server-from-setup-instructions-written-for-another-client)

  ```json
  {
    "mcpServers": {
      "glossary": {
        "command": "uv",
        "args": ["run", "python", "-m", "app.mcp_server"]
      },
      "fetch": {
        "command": "uvx",
        "args": ["mcp-server-fetch==2026.11.11", "--no-readability-js"]
      },
      "aws": {
        "type": "http",
        "url": "https://knowledge-mcp.global.api.aws"
      }
    }
  }
  ```

  登録内容と接続状態は `claude mcp list`、対話セッション内では `/mcp` で確認できる。プロジェクトで共有されたサーバーは、対話セッションで初めて使う前に承認が求められる。今回は公式ドキュメントで手順を確認した。Claude Code での実接続は未検証。[登録後の確認方法](https://code.claude.com/docs/en/mcp#managing-your-servers)

- 気づき・疑問：

  `mcpServers`、`command`、`args` は両方で共通なので、演習の用語集や Fetch の起動設定を再利用できる。AWS の設定は `url` だけだと Claude Code が `stdio` と解釈するため、移す際に `type` の確認が必要だと分かった。また、`local` の設定ファイルはホームディレクトリにあっても適用先は登録したプロジェクトだけなので、保存場所と有効範囲をそれぞれ確認する必要がある。

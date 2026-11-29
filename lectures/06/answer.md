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

  指定版の Fetch はモデルからの取得で `robots.txt` を確認し、非公開アドレスへのアクセスを既定で拒否する。AWS Knowledge は AWS が運用するサーバーで、実行ログの `search_phrase` にある検索語が AWS に渡る。[Fetch MCP Server の配布ページ](https://pypi.org/project/mcp-server-fetch/2026.11.11/)、[AWS Knowledge MCP Server の公式ドキュメント](https://awslabs.github.io/mcp/servers/aws-knowledge-mcp-server)

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：

# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：fetch_fetch の説明文は英語のまま、サーバー作者が書いたものがそのままモデルに渡っていた。aws のツール名が aws_aws___… と重なって見えたのは、「サーバー名 + _ + ツール名」で、AWS 側のツール名が aws___search_documentation だからだと分かった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py の TODO の下に server.tool()(tools.get_lecture_summary) を 1 行足して、get_lecture_summary を MCP のツールとして公開した。app/mcp_servers.json と app/mcp_agent.py は変えていない。
- 結果：
  - --list-tools のツールが 7 個から 8 個になり、glossary_get_lecture_summary が増えた。
  - 「第2回では何を学びますか？」の --trace で、[tool call] glossary_get_lecture_summary({'lecture': 2}) が呼ばれ、モデル応答は 2 回だった。
  - uv run pytest -q は 25 passed。
- 気づき・疑問：エージェント側を変えていないのに、ツールが増えて使われた。エージェントが起動のたびに、サーバーへツールの一覧を問い合わせているからだと分かった。ツールを選ぶ手がかりは、関数の説明文（「回の内容を聞かれたときに使う」）だと思う。説明文を変えたら、呼ばれ方がどう変わるかを試したい。
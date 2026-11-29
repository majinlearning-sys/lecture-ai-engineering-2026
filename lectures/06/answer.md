# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview', 'topics': ['general']})
- 気づき・疑問：演習をやりながら、外部のMCPサーバーを取り込んだり使用することにリスクがあるかもしれないと感じていたが、そのあたりの補足があったので再認識できた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.pyに、server.tool()(tools.search_glossary)を追加し、uv run python -m app.mcp_agent --trace "第2回では何を学びますか？"を実行
- 結果：glossary_get_lecture_summary({'lecture': 2})がtool callされ、正しい第２回の要約が返ってきた。
- 気づき・疑問：mcp_severs.json側に追加せずに、mcp_server.pyに追加したのがよくわからなかった。

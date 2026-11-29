# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
- 気づき・疑問：入力トークン数がAWSサーバーに接続した時は11,153トークンと他二つの場合よりオーダーが二つも上がったがなぜなのか。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py にて、MCPが使えるツールとしてget_lecture_summaryを追加
- 結果：get_lecture_summaryが呼び出される質問（第2回では何を学びますか？）を入力すると、当該ツールが呼び出され、第2回の講義の要約が出力された。
- 気づき・疑問：jsonファイルを変更して新しいMCPサーバーを追加しなくても、ツールを加えるだけでエージェントが参照できる情報を増やすことができる。

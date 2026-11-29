# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})

- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
- 気づき・疑問：
実務において使い分けとかはどのように考えればいいですか？

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

## 宿題

- 取り組んだレベル：基礎
- やったこと：
  - app/mcp_server.py に `server.tool()(tools.get_lecture_summary)` を1行追加した
  - エージェント側（mcp_servers.json、mcp_agent.py）は変更していない
- 結果：
  - --list-tools で glossary_get_lecture_summary が増えた
  - [tool call] glossary_get_lecture_summary({'lecture': 2})
  - 回答の要点：
　 - 事前学習とファインチューニングの違い、ファインチューニングが向く場面と向かない場面を理解する
　 - LoRAの考え方を理解し、Google Colab上で小さなモデルを…
- 気づき・疑問：
  - エージェントは起動のたびにサーバーにツール一覧を問い合わせるので、サーバー側だけの変更で使えるツールが増えた
  - 記載間違いの時に search_glossary と get_lecture_summary で迷っていた

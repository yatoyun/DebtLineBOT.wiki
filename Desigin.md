## Classes
```mermaid
classDiagram
class LineBotHandler {
  -DebtManager debtManager
  +handle_message(message)
  +handle_text_message(message)
}
class DebtManager {
  -DynamoDB dynamoDB
  +get_debt(userId1, userId2)
  +set_debt(userId1, userId2, amount)
  +add_debt(userId1, userId2, amount)
  +reduce_debt(userId1, userId2, amount)
}
class DynamoDB {
  +get_item(key)
  +put_item(item)
  +update_item(key, updateExpression, expressionAttributeValues)
}
class Message {
  -str type
  -str text
  -str source
}
LineBotHandler --> DebtManager
DebtManager --> DynamoDB
LineBotHandler --> Message
```

## Directory
```
line-debt-bot/
│
├── src/                           # ソースコードディレクトリ
│   ├── line_bot_handler.py        # LineBotHandlerクラスを含むファイル
│   ├── debt_manager.py            # DebtManagerクラスを含むファイル
│   └── dynamo_db.py               # DynamoDBクラスを含むファイル
│
├── tests/                         # テストコードディレクトリ
│   ├── test_line_bot_handler.py   # LineBotHandlerクラスのテストを含むファイル
│   ├── test_debt_manager.py       # DebtManagerクラスのテストを含むファイル
│   └── test_dynamo_db.py          # DynamoDBクラスのテストを含むファイル
│
├── config.py                      # url等 (gitignoreに入れる）
├── .gitignore                     # gitが無視するべきファイルやディレクトリを指定
├── requirements.txt               # プロジェクトで使用するPythonパッケージをリストアップ
└── README.md                      # プロジェクトの説明、セットアップ方法などを記述
```
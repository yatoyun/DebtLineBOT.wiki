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
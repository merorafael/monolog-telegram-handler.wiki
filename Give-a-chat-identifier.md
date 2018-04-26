To retrieve the chat_id in which the log will be sent, the recipient user will first need a conversation with 
the bot. After the conversation has started, make the request below to know the chat_id of that conversation.

**URL:** https://api.telegram.org/bot_token_/getUpdates

**Example:**

```
Request
-------
POST https://api.telegram.org/bot000000000:XXXXX-xxxxxxxxxxxxxxxxxxxxxxxxxxxxx/getUpdates

Response
--------
{
  "ok": true,
  "result": [
    {
      "update_id": 141444845,
      "message": {
        "message_id": 111,
        "from": {
          "id": 111111111,
          "first_name": "Rafael",
          "last_name": "Mello",
          "username": "merorafael"
        },
        "chat": {
          "id": 111111111,
          "first_name": "Rafael",
          "last_name": "Mello",
          "username": "merorafael",
          "type": "private"
        },
        "date": 1480701504,
        "text": "test"
      }
    }
  ]
}
```

In the above request, the chat_id is represented by the number "111111111".
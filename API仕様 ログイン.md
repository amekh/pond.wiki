# <h2 name="login">ログイン

ユーザ認証

| Item          | Description   |
| ------------- | ------------- |
| Method        | POST          |
| Action        | /login        |
| Moc           | [http:/hogehoge.com/login](http:/hogehoge.com/login) |

### Request

| Prams         | Description   |
| ------------- | ------------- |
| device_id     | デバイスID     |

### Response

| Prams         | Description   |
| ------------- | ------------- |
| result_code   | 結果コード     |
| err_msg       | エラーメッセージ |

### Example
```javascript
{
  result_code: "0",
  err_msg: ""
}
```
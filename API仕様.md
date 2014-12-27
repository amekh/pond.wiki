MENU

* [ログイン](#login)
* [ユーザ情報](#user)
    * [ユーザ作成](#user-create)
* [課金](#money)

## 共通Prams

| Prams         | Description   |
| ------------- | ------------- |
| session_id    | セッションID   |

## <h2 name="login">ログイン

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

## <h2 name="user">ユーザ情報

ユーザ情報登録

| Item          | Description   |
| ------------- | ------------- |
| Method        | POST          |
| Action        | /user         |
| Moc           | [http:/hogehoge.com/user](http:/hogehoge.com/user) |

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

ユーザ情報取得

| Item          | Description   |
| ------------- | ------------- |
| Method        | GET           |
| Action        | /user/:device_id |
| Moc           | [http:/hogehoge.com/user/Wd3vo2DsA21dSv35122DAx](http:/hogehoge.com/user) |

### Request

| Prams         | Description   |
| ------------- | ------------- |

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

## <h2 name="money">課金



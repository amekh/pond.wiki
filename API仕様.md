MENU

* [ログイン](#login)
* [ユーザ情報](#user)
    * [ユーザ作成](#user-new)
    * [ユーザ情報取得](#user-get)
    * [ユーザ情報更新](#user-update)
* [課金](#money)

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

### <h2 name="user-new">ユーザ作成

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

### <h2 name="user-get">ユーザ情報取得

| Item          | Description   |
| ------------- | ------------- |
| Method        | GET           |
| Action        | /user/:device_id |
| Moc           | [http:/hogehoge.com/user/Wd3vo2DsA21dSv35122DAx](http:/hogehoge.com/user) |

### Request

| Prams         | Description   |
| ------------- | ------------- |
| session_id    | セッションID   |

### Response

| Prams         | Description   |
| ------------- | ------------- |
| user_name     | ユーザ名       |
| level         | レベル         |
| stamina       | スタミナ       |
| experience    | 経験値         |
| result_code   | 結果コード     |
| err_msg       | エラーメッセージ |

### Example
```javascript
{
  user_name: "matz"
  level: "91"
  stamina: "100"
  experience: "9982"
  result_code: "0",
  err_msg: ""
}
```

### <h2 name="user-update">ユーザ情報更新

| Item          | Description   |
| ------------- | ------------- |
| Method        | PUT           |
| Action        | /user/:device_id |
| Moc           | [http:/hogehoge.com/user](http:/hogehoge.com/user) |

### Request

| Prams         | Description   |
| ------------- | ------------- |
| session_id    | セッションID     |
| user_name     | 変更するユーザ名 |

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



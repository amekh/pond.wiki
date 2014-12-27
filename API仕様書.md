MENU

* [ログイン](#login)
* [ユーザ情報](#user)
* [課金](#money)

## <h2 name="login">ログイン

ユーザ認証を行う

### Request

| Prams         | Description   |
| ------------- | ------------- |
| user          | ユーザ名       |
| password      | パスワード     |

### Response

**Success**
```javascript
{
  resp_code: "0",
  err_msg: ""
}
```

**Fail**
```javascript
{
  resp_code: "500",
  err_msg: "認証エラー"
}
```

## <h2 name="user">ユーザ情報

## <h2 name="money">課金



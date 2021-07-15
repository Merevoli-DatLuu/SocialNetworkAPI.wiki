# user/verify-user - Xác thực tài khoản người sử dụng

## **HTTP/1.1 GET** ```/api/v1/user/verify-user```

* *Permission*: ```everyone```
* *Require Logged In*: ```false```

### Parameter:

| Field       | Method | Type   | Description                       | Required                                 |
|------------ |--------|--------|---------------------------------- |----------------------------------------- |
| token       | GET    | string | Mã token để xác thực tài khoản    | *                                        |

### Success 200:

| Field    | Type   | Description        |
| -------- | ------ | ------------------ |
| status   | string | Trạng thái         |
| message  | string | Thông báo chi tiết |

### Example:

```json
{
    'status': 'success',
    'message': 'Activate successfully!'
}
```
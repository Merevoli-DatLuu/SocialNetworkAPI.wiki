# user/register - Đăng kí tài khoản người dùng mới

## **HTTP/1.1 POST** ```/api/v1/user/register```

* *Permission*: ```everyone```
* *Require Logged In*: ```false```

### Parameter:

| Field       | Method | Type   | Description       | Required                                 |
|------------ |--------|--------|-------------------|----------------------------------------- |
| email       | POST   | string | Tên tài khoản     | *                                        |
| first_name  | POST   | string | Tên người dùng    | *                                        |
| last_name   | POST   | string | Họ người dùng     |                                          |
| age         | POST   | int    | Tuổi              | * và phải trên 18 tuổi                   |
| password    | POST   | string | Mật khẩu          | * độ dài > 8 và phải có kí tự chữ và số  |

### Success 200:

| Field    | Type   | Description        |
| -------- | ------ | ------------------ |
| status   | string | Trạng thái         |
| message  | string | Thông báo chi tiết |

### Example:

```json
{
    "status": "success",
    "message": "Register successful!"
}
```

**Sau khi đăng kí sẽ có email gửi đến hộp thư của người dùng để xác thực tài khoản**

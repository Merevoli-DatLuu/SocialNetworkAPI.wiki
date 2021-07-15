# user/ - Thay đổi mật khẩu tài khoản

## **HTTP/1.1 GET** ```/api/v1/user/```

* *Permission*: ```everyone```
* *Require Logged In*: ```true```
* *Require Verified User*: ```true```

### Parameter:

| Field             | Method | Type   | Description       | Required                                 |
|------------------ |--------|--------|-------------------|----------------------------------------- |

### Success 200:

| Field    | Type   | Description                    |
| -------- | ------ | ------------------------------ |
| status   | string | Trạng thái                     |
| message  | string | Thông báo chi tiết             |
| data     | array  | danh sách thông tin người dùng |

### Example:

```
{
    "status": "success",
    "message": "Get all user successfully (exclude current user)",
    "data": [
        {
            "id": 2,
            "email": "admin@socialnetwork.com",
            "first_name": "Admin",
            "last_name": "",
            "age": 20,
            "is_verified": false,
            "date_joined": "2021-07-14T07:01:03.589985Z",
            "last_login": "2021-07-14T08:39:06.231453Z",
            "is_admin": true,
            "is_active": true,
            "is_staff": true,
            "is_superuser": false
        }
    ]
}
```

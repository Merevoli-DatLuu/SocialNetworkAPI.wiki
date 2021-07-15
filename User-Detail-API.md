# user/<user_id>  - Lấy thông tin người dùng cụ thể

## **HTTP/1.1 GET** ```/api/v1/user/<user_id>```

* *Permission*: ```everyone```
* *Require Logged In*: ```true```
* *Require Verified User*: ```true```

### Parameter:

| Field             | Method | Type   | Description       | Required                                 |
|------------------ |--------|--------|-------------------|----------------------------------------- |

### Success 200:

| Field    | Type   | Description          |
| -------- | ------ | -------------------- |
| status   | string | Trạng thái           |
| message  | string | Thông báo chi tiết   |
| data     | json   | thông tin người dùng |

### Example:

```
{
    "status": "success",
    "message": "Get detail of current user successfully",
    "data": {
        "id": 12,
        "email": "datluu.1702@gmail.com",
        "first_name": "Test",
        "last_name": "",
        "age": 19,
        "is_verified": true,
        "date_joined": "2021-07-15T02:22:32.332754Z",
        "last_login": "2021-07-15T07:31:36.941445Z",
        "is_admin": false,
        "is_active": true,
        "is_staff": false,
        "is_superuser": false
    }
}
```

### Images

![](https://github.com/Merevoli-DatLuu/SocialNetworkAPI/blob/master/preview/user-detail.png)

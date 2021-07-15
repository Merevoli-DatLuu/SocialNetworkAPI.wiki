# user/change_password - Thay đổi mật khẩu tài khoản

## **HTTP/1.1 POST** ```/api/v1/user/change_password```

* *Permission*: ```everyone```
* *Require Logged In*: ```true```
* *Require Verified User*: ```true```

### Parameter:

| Field             | Method | Type   | Description       | Required                                 |
|------------------ |--------|--------|-------------------|----------------------------------------- |
| old_password      | POST   | string | Mật khẩu cũ       | *                                        |
| new_password      | POST   | string | Mật khẩu mới      | * độ dài > 8 và phải có kí tự chữ và số  |
| confirm_password  | POST   | string | Mật khẩu xác nhận | * và phải trừng với new_password         |

### Success 200:

| Field    | Type   | Description        |
| -------- | ------ | ------------------ |
| status   | string | Trạng thái         |
| message  | string | Thông báo chi tiết |

### Example:

```
{
    "status": "success",
    "message": "Change password successfully!"
}
```

### Images

![](https://github.com/Merevoli-DatLuu/SocialNetworkAPI/blob/master/preview/user-change-password.png)
# user/login - Đăng nhập tài khoản người sử dụng

## **HTTP/1.1 POST** ```/api/v1/user/login```

* *Permission*: ```everyone```
* *Require Logged In*: ```false```
* *Require Verified User*: ```true```

### Parameter:

| Field       | Method | Type   | Description       | Required    |
|------------ |--------|--------|-------------------|------------ |
| email       | POST   | string | Tên tài khoản     | *           |
| password    | POST   | string | Mật khẩu          | *           |

### Success 200:

| Field    | Type   | Description                  |
| -------- | ------ | ---------------------------- |
| status   | string | Trạng thái                   |
| message  | string | Thông báo chi tiết           |
| data     | json   | access token & refresh token |

### Example:

```
{
    "status": "success",
    "message": "Login successfully",
    "data": {
        "refresh_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoicmVmcmVzaCIsImV4cCI6MTYyNjQyMDcwNiwianRpIjoiMjRhYzlmZTljNDhjNDY2NDhhYWQ0Yzc3MjlhNDUzZTUiLCJ1c2VyX2lkIjoxMn0.bUK2ZMnNe5vcFBU2KFsZDsmBIoYm-X-PzirOFuD7hDA",
        "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ0b2tlbl90eXBlIjoiYWNjZXNzIiwiZXhwIjoxNjI2MzM3OTA2LCJqdGkiOiJiOTAzMWFhY2FhMDM0ZTkzYmEzOTRkZTk0ODY0NDFkNiIsInVzZXJfaWQiOjEyfQ.nIk0kPnP5a0xVWIBtSqU-ewXhlriq11yIJCSFA7Woi8"
    }
}
```

### Images

![](https://github.com/Merevoli-DatLuu/SocialNetworkAPI/blob/master/preview/user-login.png)
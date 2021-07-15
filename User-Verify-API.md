# user/verify-user - Xác thực tài khoản người sử dụng

## **HTTP/1.1 GET** ```/api/v1/user/verify-user```

* *Permission*: ```everyone```
* *Require Logged In*: ```false```

### Query Parameter:

| Field       | Method | Type   | Description                       | Required                                 |
|------------ |--------|--------|---------------------------------- |----------------------------------------- |
| token       | GET    | string | Mã token để xác thực tài khoản    | *                                        |

### Success 200:

| Field    | Type   | Description        |
| -------- | ------ | ------------------ |
| status   | string | Trạng thái         |
| message  | string | Thông báo chi tiết |

### Example:

```
{
    'status': 'success',
    'message': 'Activate successfully!'
}
```

### Images

![](https://github.com/Merevoli-DatLuu/SocialNetworkAPI/blob/master/preview/user-verify-3.png)

**Bấm vào link để xác thực**

![](https://github.com/Merevoli-DatLuu/SocialNetworkAPI/blob/master/preview/user-verify-4.png)

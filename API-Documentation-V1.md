Social Network API - Version 1

### API diagrams

```
MODULES

User
------
/api/v1/user/register                        # POST: Register
/api/v1/user/verify-user                     # GET:  Verify User
/api/v1/user/login                           # POST: Login
/api/v1/user/change_password                 # POST: Change Password
/api/v1/user/reset-password                  # POST: Reset Password
/api/v1/user/reset-comfirm-password          # POST: Confirm Reset Password 
/api/v1/user/me                              # GET:  View Current User's Profile
/api/v1/user/<user_id>                       # GET:  View Specific User's Profile
/api/v1/user/                                # GET:  View All Users

Post
------
/api/v1/post/create                          # POST: Create A New Post
/api/v1/post/<post_id>                       # PUT: Update A Post
/api/v1/post/<post_id>                       # GET: View A Post
/api/v1/post/                                # GET: View All Posts Current User Can
/api/v1/post/<post_id>                       # DELETE: Delete A Post

Likepost
------------
/api/v1/like-post/<post_id>                  # POST: Like A Post
/api/v1/like-post/<post_id>                  # DELETE: Unlike A Post
/api/v1/like-post/<post_id>                  # GET: Get All User Liked

Comment
-----------
/api/v1/comment/<post_id>                    # POST: Comment A Post or A Comment
/api/v1/comment/<comment_id>                 # PUT: Update A Comment
/api/v1/comment/<comment_id>                 # DELETE: Delete A Comment
/api/v1/comment/<post_id>                    # GET: Get All Comments
/api/v1/comment/<post_id>/sub/<comment_id>   # GET: Get All Subcomments  
```


### API References

#### User
1. [`/api/v1/user/register`](https://github.com/Merevoli-DatLuu/SocialNetworkAPI/wiki/User-Register-API)     
2. [`/api/v1/user/verify-user`](https://github.com/Merevoli-DatLuu/SocialNetworkAPI/wiki/User-Verify-API)     
3. [`/api/v1/user/login`](https://github.com/Merevoli-DatLuu/SocialNetworkAPI/wiki/User-Login-API)     
4. [`/api/v1/user/change_password`](https://github.com/Merevoli-DatLuu/SocialNetworkAPI/wiki/User-Change-Password-API)     
5. [`/api/v1/user/reset-password`](https://github.com/Merevoli-DatLuu/SocialNetworkAPI/wiki/User-Reset-Password-API)     
6. [`/api/v1/user/reset-comfirm-password`](https://github.com/Merevoli-DatLuu/SocialNetworkAPI/wiki/User-Reset-Confirm-Password-API)     
7. [`/api/v1/user/me`](https://github.com/Merevoli-DatLuu/SocialNetworkAPI/wiki/User-Profile-API)     
8. [`/api/v1/user/<user_id>`](https://github.com/Merevoli-DatLuu/SocialNetworkAPI/wiki/User-Detail-API)     
9. [`/api/v1/user/`](https://github.com/Merevoli-DatLuu/SocialNetworkAPI/wiki/User-List-API)     

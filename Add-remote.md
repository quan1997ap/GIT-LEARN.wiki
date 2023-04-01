### 1. Set Remote git

git branch --set-upstream-to=origin/master

below is used to a add a new remote:

```git remote add origin git@github.com:User/UserRepo.git```

below is used to change the url of an existing remote repository:

```git remote set-url origin git@github.com:User/UserRepo.git```


### 2. Quản lý tài khoản git

![image](https://user-images.githubusercontent.com/38683698/204179740-cc5bc740-2b26-40cc-8b76-25786379d0a3.png)



### 3. For 2FA-enabled users, a personal access token (PAT) must be used instead of a password
Pull push bằng access token

**- Tạo mới token**
![image](https://user-images.githubusercontent.com/38683698/229299696-01ca92f1-0ca6-4c49-ab18-b965f5d851ef.png)

**Lưu lại token đã tạo - Vì chỉ hiện 1 lần**
![image](https://user-images.githubusercontent.com/38683698/229301633-2a343d0d-4938-4117-a25b-64bc2060181e.png)

**Pull/Push**
```
username: git user
pass: là token vừa tạo
repo: Xem trong mục clone project [HTTPS]
```
![image](https://user-images.githubusercontent.com/38683698/229301568-d6c63183-a4be-4789-ba04-685c7f80c62a.png)
![image](https://user-images.githubusercontent.com/38683698/229301871-e8422b88-2f13-4362-bd5d-9364fc8241eb.png)




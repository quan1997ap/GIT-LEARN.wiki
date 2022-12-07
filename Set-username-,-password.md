Chú ý. Git ăn theo user => Nếu pull project theo user nào thì nên dùng user đó ( Xóa đi pull lại với đúng user )

**1. Set username, password**

```
git config --global user.name "quannt1997"
git config --global user.email "quannt@gto-software.com"
```

```
git config --global user.name "quan1997ap"
git config --global user.email "quan1997ap@gmail.com"
````

```
git config --global user.name "<username>"
git config --global user.email "<email>"
```


**2. git require nhập user/pw mỗi lần pull, push**
```
config --global credential.helper wincred
git pull
```
Nhập username, password. Từ lần sau, sẽ không cần nhập lại nữa

**3. Tạo pass đăng nhập**

https://stackoverflow.com/questions/68775869/message-support-for-password-authentication-was-removed-please-use-a-personal
=> account cho git bash dạng "quan1997ap/ pass vừa gen"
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
git config --global credential.helper wincred
git pull
```
Nhập username, password. Từ lần sau, sẽ không cần nhập lại nữa

**3. Tạo pass đăng nhập  git hub**

https://stackoverflow.com/questions/68775869/message-support-for-password-authentication-was-removed-please-use-a-personal
=> account cho git bash dạng "quan1997ap/ pass vừa gen"
![image](https://user-images.githubusercontent.com/38683698/208282229-76677ccf-e910-47d7-af2b-a631d931affa.png)
![image](https://user-images.githubusercontent.com/38683698/208282235-3cc69da0-ff8f-4765-862e-b525a09b985a.png)
![image](https://user-images.githubusercontent.com/38683698/208282240-0a29f9cc-b58d-4319-b2ab-24528adbc813.png)
![image](https://user-images.githubusercontent.com/38683698/208282246-6980f0eb-57e8-4dd9-a3fa-65ffdf1f1098.png)




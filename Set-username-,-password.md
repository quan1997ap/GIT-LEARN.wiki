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
run git config --global credential.helper wincred
run git pull
``
Nhập username, password. Từ lần sau, sẽ không cần nhập lại nữa
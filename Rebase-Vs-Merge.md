https://backlog.com/git-tutorial/vn/stepup/stepup2_8.html 

https://xuanthulab.net/lenh-git-merge-va-rebase-gop-va-viet-lai-lich-su-commit.html

![Merge vs rebase](https://images.viblo.asia/024fc4ae-0262-446e-8f19-eefb22f82a62.png)

## Giống nhau
- Đều để merge các commit

## Khác nhau
**Merge master -> beta**  
- Các commit chung gom nhóm tạo thành base
- Tính từ commit base.Các commit sau sẽ sắp xếp theo thời gian.
- Gom nhóm tất cả commit vào 1 commit trước khi merge ```git merge --squash issue1```
![image](https://user-images.githubusercontent.com/38683698/208479656-11d1e279-c401-45f4-8b44-604dfc6c3bf6.png)


**Rebase beta -> master** 

- Như trên hình trên, trước thời điểm rebase, nhánh master có các commit cơ sở giống với nhánh beta đó là: C1, C2, C2
- Lệnh git rebase sẽ đưa toàn bộ nhánh beta làm base của master, do vậy các commit tiếp theo sau commit cơ sở ban đầu của master sẽ được nối tiếp vào, trong đó có thay đổi lại lịch sử commit, cũng sử lý xung đột giữa commit B2 và D1 để viết lại commit D1 thành D1'
![image](https://user-images.githubusercontent.com/38683698/208479832-68c1f458-a818-4a72-9964-844cd2869144.png)

## VD. Rebase master vào issue3
**Bước 1:**
Checkout các nhánh issue3 và master và pull code mới nhất

**Bước 2:**
```
git checkout issue3
git rebase master
```

**Bước 2.1: Xử lý CONFLICT**

Sau khi đã chỉnh sửa chổ xung đột thì không commit, mà hãy chỉ định lựa chọn --continue trong lệnh rebase rồi thực hiện. Để tránh tạo nhiều commit
```
git add myfile.txt
git rebase --continue
```


Bước 2.2: Push code
```
git push -f
```

**Note**
If you would prefer to skip this patch, instead run "git rebase --skip".

Bỏ không rebase nữa
To check out the original branch and stop rebasing run "git rebase --abort".



## VD. Rebase master vào issue3
```
git checkout issue3
git merge master

Bỏ merge
git merge --abort
```

## VD. Đổi tên commit 
```git commit --amend```
https://backlog.com/git-tutorial/vn/stepup/stepup2_8.html 
https://xuanthulab.net/lenh-git-merge-va-rebase-gop-va-viet-lai-lich-su-commit.html
## Giống nhau
- Đều để merge các commit

## Khác nhau
**Merge** Các commit sẽ sắp xếp theo thời gian

**Rebase** sẽ giúp loại bỏ những commit không cần thiết như khi sử dụng **git merge** và giúp tạo ra lịch sử commit có dạng tuyến tính, xuyên suốt project từ khi bắt đầu cho đến hiện tại. Ta có thể dễ dàng điều hướng và kiểm tra lịch sử project bằng **git log**.

![Merge vs rebase](https://images.viblo.asia/024fc4ae-0262-446e-8f19-eefb22f82a62.png)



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

**Note**
If you would prefer to skip this patch, instead run "git rebase --skip".

Bỏ không rebase nữa
To check out the original branch and stop rebasing run "git rebase --abort".



## 2. merge **issue3** => **master**

git checkout issue3


## Bỏ merge
```
git merge --abort
```
## Giống nhau
- Đều để merge các commit

## Khác nhau

**Rebase** sẽ giúp loại bỏ những commit không cần thiết như khi sử dụng **git merge** và giúp tạo ra lịch sử commit có dạng tuyến tính, xuyên suốt project từ khi bắt đầu cho đến hiện tại. Ta có thể dễ dàng điều hướng và kiểm tra lịch sử project bằng **git log**.

![Merge vs rebase](https://images.viblo.asia/024fc4ae-0262-446e-8f19-eefb22f82a62.png)



## 1. rebase issue3 => master

* Switched to branch 'issue3' :  ```Switched to branch 'issue3'```
```git rebase master```

## 2. merge **issue3** => **master**

git checkout issue3


## Bỏ merge
```
git merge --abort
```
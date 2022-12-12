
![image](https://user-images.githubusercontent.com/38683698/206984166-51646d00-3da9-4603-bd3c-84482de89374.png)


### BRANCH
1. Xóa nhánh beta, trên remote có tên origin
   `git push origin --delete beta`
2. Kiểm tra các nhánh có trên remote
   `git branch -a`
3. Ghi đè nhánh với --force ( ghi đè toàn bộ một nhánh ở remote bởi một nhánh ở master, dùng lệnh này cận thận ) 
   VD: ghi đè toàn nhánh master ở remote, giống với master của local
   `git push --force origin master`

### GIT PUSH
1. Nếu là lần đầu tiên đẩy Local Repo lên Remote Repo => tạo liên kết giữ local & remote
   
    ```git push -u origin master```

2. Đẩy dữ liệu lên remote của nhánh master

   ```git push```

3. Đẩy lên một nhánh cụ thể

   ```git push origin main```

4. Đẩy tất cả các nhánh ở local lên server có tên origin:

   ```git push origin --all```

### CHERRY-PICK
Dùng để lấy commit từ nhánh khác vào nhánh hiện tại
1. Lấy 1 commit từ 1 brach bỏ vào master( git checkout master )

   **1.1. Nếu muốn thêm 1 vài commit, không liên tục**

        git cherry-pick commit_id1 commit_id3

   **1.2. Nếu muốn thêm 1 loạt commit lần lượt cạnh nhau**

        git cherry-pick commit_id1...commit_id5

   **1.3. Cherry-pick VS Merge**

        - Cherry-pick có thể lấy nhiều commit, ở nhiều vị trí khác nhau.
        - Merge sẽ lấy commit cuối cùng để merge với nhau
        - git cherry-pick branch-X = git merge

2. Từ 2 nhánh bất kì
   `git cherry-pick dev~2`
    git cherry-pick <commit>`


### Git Log
1. Show log
  `git log --oneline`


### SO SÁNH "git fetch" và "git pull"
1. Tổng quan
   ![](https://img.codehub.com.vn/post/fff4e84367341cd7981e4b7e619dfb8e.png)

2. git fetch 
  - Khi chạy câu lệnh `git fetch $remote_origin`.  
    Git sẽ tải về dữ liệu của tất cả các branch của repository trên remote server nằm tại địa chỉ quy định bởi $remote_origin và cập nhật dữ liệu này với 
    dữ liệu của cách branch phía dưới máy local.
  - Tuy nhiên git fetch không cập nhật dữ liệu của working copy. Các thay đổi trên remote server không ảnh hưởng tới local.
  - checkout một nhánh + `git status` : Hiển thị sự khác biệt giữ remote & local

3. git pull 
  - Git sẽ áp thực hiện việc fetch dữ liệu của repository và merge các thay đổi này vào tập tin dưới local.
  - Câu lệnh git pull sẽ có thể gây ra xung đột (conflict) trong khi merge.

### Git RESET (default = –mixed)
  - Đưa code về trạng thái của commit : sử dụng kèm `git log`
   `git reset <commit>`         : giữ lại các thay đổi
   `git reset --soft <commit>`  : Giữ lại các thay đổi
   `git reset --hard <commit>`  : Không giữ các đổi

  - Sau khi reset muốn push lại nhánh
   `git push -f origin MyBranch`
   
   

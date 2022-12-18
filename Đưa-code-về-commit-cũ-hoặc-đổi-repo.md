## 1. Để đưa code về commit commitId_2
```
|--commitId_1   --- HEAD
|--commitId_2 
```

## Reset
```
1. Không lấy các thay đổi ở commit commitId_1
git reset --hard commitId_2 

2. Lấy các thay đổi ở commit commitId_1
git reset --soft commitId_2


Push code ghi đè commit
git push --force
```

## Bỏ Reset
```
git reset --hard commitId_2 
Hoặc 
git pull
```


- Đang merge dở bỏ đi
```
git reset --hard HEAD^

Hoặc

git merge --abort
```

## 2. Đổi repo
git remote add origin https://github.com/quan1997ap/m24h.git

1. git clone repo mới + giữ node module
2. copy code repo cũ qua rồi push


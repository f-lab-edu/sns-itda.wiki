## 📁 sns-itda의 ERD

### ✅ Used RDBMS
- MySQL

### ✅ Index
기본적으로 생성되는 Primary Key 인덱스 외에도 조건으로 자주 사용되는 컬럼으로 인덱스를 구성했습니다.
- user: userId
- post: userId
- image: postId
- follow: userId, followUserId

![](https://user-images.githubusercontent.com/50859560/103099160-b69cf600-4650-11eb-8bf6-505cbff6cf9a.png)
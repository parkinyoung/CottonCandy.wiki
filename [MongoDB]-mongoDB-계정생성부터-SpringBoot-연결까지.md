1. mongoDB 계정생성

1) show dbs; : 데이터베이스 목록 노출
2) use {databaseName} && db.dropDatabase(); 

비밀번호 id로 접속 ./bin/mongo localhost:11000 -u "npay" -p "npay" --authenticationDatabase "admin"
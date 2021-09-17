## DB접속
> 도커 컨테이너 실행시 `MYSQL_ROOT_PASSWORD=mariadb` 는 root 슈퍼유저의 pw가 mariadb란 의미다.   
> ex: `docker run --name mariadb -d -p 3306:3306 -e MYSQL_ROOT_PASSWORD=mariadb mariadb`

root 슈퍼유저로 DB 콘솔 접속: `mysql -u root -p`

db 콘솔에서 나가기: `exit;`

## DB관리

db 목록: `show databases;`

db 사용: `use (db이름);`



## 그 외 작업

**DB 한글 인코딩설정**  
https://logical-code.tistory.com/122

설치만 하면  
![image](https://user-images.githubusercontent.com/30483337/133746077-48fdb171-2fdb-4125-ab08-41bca66587eb.png)

사진처럼 Characterset이 lain1인 것들이 있다.

1. 컨테이너 내부에 nano, vim 설치
2. 우리는 `Client`, `Conn.`의 Characterset만 바꿔주면 되므로  

   `vi /etc/mysql/my.cnf`로 파일을 vim으로 열고 아래를 추가한다.  

   ```shell
   [client]
   default-character-set=utf8mb4
   [mysql]
   default-character-set=utf8mb4

   ```
3. 컨테이너를 restart하지 않아도 다시 DB에 접속한 뒤 status를 쳐보면 정상적으로 변경된 것을 볼 수 있다.
## DB접속
> 도커 컨테이너 실행시 `MYSQL_ROOT_PASSWORD=mariadb` 는 root 슈퍼유저의 pw가 mariadb란 의미다.   
> ex: `docker run --name mariadb -d -p 3306:3306 -e MYSQL_ROOT_PASSWORD=mariadb mariadb`

root 슈퍼유저로 DB 콘솔 접속: `mysql -u root -p`

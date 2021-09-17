
## 이미지 관리

이미지 다운받기: `docker pull (이미지 이름):(태그)` //태그 빼면 최신 버전으로 다운받아진다.

전체 이미지 조회: `docker images` 또는 `docker images -a`

특정 이미지 조회: `docker images (이미지이름)`

**이미지 삭제**  

- 운영중인 컨테이너에서 사용하지 않는 이미지일 때: `docker rmi (이미지이름):(태그)`

- 운영중인 컨테이너에서 사용중인 이미지:  
  `docker rm -f $(docker ps -aq --filter ancestor=nginx:alpine)` // $()에서 특정 이미지를 사용하는 컨테이너 id목록 출력함
  `docker rmi (이미지이름)`  
  > 이미지 강제 삭제 (권장하지 않음): `docker rmi -f (이미지이름):(태그)`  
  > 이미지 고유 id는 살아있고 이미지 이름, 태그만 사라지기때문에 컨테이너는 이름없이 계속 돌아가기때문

- volume, network도 같이 prune해주는게 좋다.

## 컨테이너 관리

컨테이너 생성: `docker run (옵션) (값) (이미지이름):(태그)`

전체 컨테이너 목록: `docker ps -a`  
실행된 컨테이너만 목록: `docker ps`

컨테이너 중지: `docker stop (컨테이너 이름)`

컨테이너 재시작: `docker restart (컨테이너 이름)`

컨테이너, 이미지 정보 보기: `docker inspect (컨테이너 or 이미지 이름)`

**컨테이너 삭제**

- 전체 컨테이너 삭제: `docker rm -f $(docker ps -aq)` //ps -q옵션: 컨테이너 아이디만 출력해줌  

- 컨테이너 삭제: `docker rm (컨테이너 이름)`  

- 컨테이너 (중지없이) 강제 삭제: `docker rm -f (컨테이너이름)` 

**컨테이너 접속**

- 컨테이너 내부 콘솔에 접속: `docker -it exec (컨테이너이름) /bin/bash` 또는 `docker -it exec (컨테이너이름) bash`

## 볼륨

볼륨 목록: `docker volume ls`

잉여 볼륨 삭제: `docker volume prune`

## 네트워크

네트워크 목록: `docker network ls` 

잉여 네트워크 삭제: `docker network prune`

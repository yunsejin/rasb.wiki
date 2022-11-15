#  마리아DB를 이용한 HACCP 관리시스템에 설치되는 온,습도 모니터링 시스템 개발
## 마리아DB 설정
1. 라즈베리파이 터미널에서 _**sudo apt-get install mariadb-server**_를 쳐줍니다.

2. _**sudo service mysql start**_<br>
   _**sudo service mysql status**_<br>
   명령어로 마리아DB에 접속합니다.

3. _**sudo mysql -u root -p**_<br>
   초기 비밀번호인 root로 DB에 접속합니다.

4. _**set password for 'root'@'localhost'=password('1234');**_<br>
   비밀번호를 변경합니다.

5. _**CREATE user 'pi'@'%' IDENTIFIED BY '1234';**_<br>
   아이디와 패스워드를 입력합니다.

6. _**CREATE DATABASE pi_dht11 CHARACTER SET utf8 collate utf8_general_ci;**_<br>
   데이터베이스를 생성합니다.

7. _**grant all privileges on pi_dht11. to 'pi'@'%';**_<br>
   _**grant all privileges on *.* to pi@'%' identified by '1234';**_<br>
   _**flush privileges;**_<br>
   계정에 권한을 부여합니다.

8. _**exit**_<br>
   _**mysql -u pi -p**_<br>
   _**1234**_<br>
   본인의 계정과 비밀번호를 입력해서 접속합니다.

9. _**show databases;**_<br>
   _**use pi_dht11**_<br>
   본인의 데이터베이스를 출력합니다.

10. _**CREATE TABLE collect_data(sensor varchar(30) not null, collect_time datetime not null, temp_c float, temp_f float, humidity float);**_<br>
   본인의 데이터베이스에 테이블을 생성합니다.

11. _**show tables;**_<br>
    _**INSERT INTO collect_data VALUES('dht11','2022-10-20 18:23:00',20,90.1,40);**_<br>
    _**describe collect_data;**_<br>
    _**select * from collect_data;**_<br>
    테이블 및 데이터를 확인합니다.

12. _**truncate collect_data;**_<br>
    _**select * from collect_data;**_<br>
    콜렉트 데이터를 삭제하고 테이블 데이터를 확인합니다.

## node-red 설정

13. 우측 바에 팔렛트 관리에 들어간 뒤 설치가능한 노드에서 mysql을 검색 후 node-red-node-mysql을 설치합니다.

14. 아래 사진처럼 만들고 본인이 사용하는 것에 맞게 설정합니다.
![캡처11](https://user-images.githubusercontent.com/100738553/197838596-93f7b513-2301-439f-a9ce-c829dfd23064.PNG)

15. 아래 사진처럼 function을 작성합니다.
![캡처10](https://user-images.githubusercontent.com/100738553/197838857-2b836624-0452-4a3e-9309-d4e2a13ef77f.PNG)

_**var sensor = msg.topic;**_

_**var timezoneOffset = new Date().getTimezoneOffset() * 60000; var timezoneDate = new Date(Date.now() - timezoneOffset); var collect_time = timezoneDate.toISOString().slice(0, 19).replace('T', ' ');**_

_**var temp_c = msg.payload;**_

_**var temp_f = temp_c * (9/5) +32;**_

_**var humidity = msg.humidity;**_

_**msg.payload = [sensor, temp_c, temp_f, humidity, collect_time]**_

_**msg.topic="INSERT INTO collect_data (sensor,temp_c,temp_f,humidity,collect_time)"; msg.topic=msg.topic+"VALUES(?,?,?,?,?)";**_

_**return msg;**_

16. 아래 사진처럼 mysql을 설정합니다.


![캡처9](https://user-images.githubusercontent.com/100738553/197838927-49135397-b350-4b92-ac64-c7b0d8f55395.PNG)

17. 우측 상단에 배포하기를 누릅니다.

18. 다시 라즈베리파이 터미널로 본인의 db계정에 접속합니다.

## 결과값 출력

19. _**select * from collect_data;**_<br>
    데이터를 확인합니다.<br>
![캡처12](https://user-images.githubusercontent.com/100738553/197839225-47bf978b-aef2-4bc4-8de9-387e99a8bc1b.PNG)


# node-red를 이용한 대시보드 활용

## node-red 설정

1. node-red에 접속해줍니다.

<img src = "https://user-images.githubusercontent.com/100738553/197784494-c648db9e-cdf8-4324-9171-667f5efedd54.PNG" height="400px" weith= "400px"></img>

2. 우측 상단 바에서 팔렛트관리에 접속 후 설치가능한 노드에서 dashboard를 검색한 뒤 dashboard-evi를 설치해줍니다.

3. inject, rpi-dht, funtion, gauge(2)를 배치합니다.

![캡처7](https://user-images.githubusercontent.com/100738553/197785146-abce3892-2763-4bb4-9a10-1bc8905e74b9.PNG)

4. inject를 더블클릭하여 지정한 시간간격을 반복하게 설정하고 자신이 원하는 갱신 시간을 설정해줍니다.

5. rpi-dht22를 더블클릭하여 자신이 쓰는 rpi 센서로 변경 후 자신이 사용하는 gpio 핀번호로 변경합니다.

6. function의 코드를 아래처럼 설정해줍니다.

   _**msg.payload = msg.humidity;**_

   _**return msg;**_

7. 우측 바에서 dashboard를 선택 후 +tab을 누른 뒤 +group을 클릭해줍니다.

8. gauge의 노드를 아래 사진과 같이 설정해줍니다.

![캡처6](https://user-images.githubusercontent.com/100738553/197785947-e80151d9-a425-4f1d-ae76-5ebf8eba8af9.PNG)

9. 위 사진 처럼 다른 gauge를 units = % , max = 100으로 설정하고 label과 name을 습도로 맞춰줍니다.

## 결과값 출력

10. 우측 상단에 배포하기를 누르고 대시보드에 접속합니다.

![캡처8](https://user-images.githubusercontent.com/100738553/197786646-ab1c1b27-c158-47db-b780-c826c566e8e0.PNG)


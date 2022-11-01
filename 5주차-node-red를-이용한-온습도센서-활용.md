# node-red를 이용한 온습도센서 활용

## node-red 설정

1. 아래 사진과 같이 node-red에 접속해줍니다.

<img src = "https://user-images.githubusercontent.com/100738553/197781535-87b8968f-01fe-4920-9afa-9bd58bc83674.PNG" height="500px" weith= "500px"></img>


2. 아래 사진처럼 url이 할당되면 크롬에 url을 붙혀넣기 합니다.

![캡처2](https://user-images.githubusercontent.com/100738553/197781941-1d69fd94-2451-4039-b9e1-314d52bd424f.PNG)

3. 우측 상단 바에서 팔레트 관리를 클릭 후 설치가능한 노드에서 dht를 검색한 뒤 node-red-contrib-dht-sensor를 설치해줍니다.

4. 좌측 필터에 inject, dht, debug를 검색하여 아래 사친처럼 만들어 줍니다.

![캡처3](https://user-images.githubusercontent.com/100738553/197782629-69af7b19-b5e4-4a1b-916d-97a2f532a026.PNG)

5. rpi-dht22를 더블클릭하여 설정을 바꿀 수 있는데 pin numbering을 BCM GPIO로 바꾸고 자신이 사용하는 센서와 핀 번호를 바꿔줍니다.

6. debug를 더블클릭하여 msg오브젝트 전체로 대상을 바꿔줍니다.

## 결과값 출력

7. 우측 상단 바에 창 -> 디버그 메세지를 누른 뒤 타임스테프를 진행시키고 디버그 창을 확인하면 아래 사진처럼 나오게 됩니다.

![캡처4](https://user-images.githubusercontent.com/100738553/197783427-36c9b67d-7b9d-4a5f-97d9-3a4e799d1264.PNG)


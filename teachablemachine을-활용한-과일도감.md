1. https://teachablemachine.withgoogle.com/에 접속합니다.
<img src = "https://user-images.githubusercontent.com/100738553/206859398-ff6bd789-87b5-49ea-bb05-487938e66728.PNG"></img>
2. 이미지프로젝트에 접속합니다.
![캡처1](https://user-images.githubusercontent.com/100738553/206859424-e1eaa789-5ed9-49af-8667-a2c7e12f2f60.PNG)
3. 웹캠을 누르고 디바이스 연동을 허용시킵니다.
![캡처2](https://user-images.githubusercontent.com/100738553/206859463-1e6d6823-3a6b-4bfb-8b6c-2b4baac38af9.PNG)
4. 학습시킬 과일을 길게 눌러서 녹화하기로 학습시켜줍니다. 저는 바나나,딸기,감,귤,레몬을 학습시켰습니다.
![캡처3](https://user-images.githubusercontent.com/100738553/206859480-0b338725-aa86-4947-a4da-d2b2449b3cf3.PNG)
5. 각각 과일마다 이름을 바꿔준 뒤에, 모델 학습시키기를 누릅니다.
![캡처4](https://user-images.githubusercontent.com/100738553/206859528-0b577d49-d140-4500-bdec-c4caa18c3568.PNG)
6. 웹캠과 이미지파일을 활용하여 테스트를 진행해봅니다.
![캡처6](https://user-images.githubusercontent.com/100738553/206859580-6ab72109-6eef-437b-9e9c-abbf1ecc4449.PNG)
7. 모델 내보내기 클릭 후 모델 다운로드를 해줍니다.
![캡처7](https://user-images.githubusercontent.com/100738553/206859618-4ae0fd99-aceb-44cf-8891-3a4f3fb3b062.PNG)
8. index.html파일을 생성해줍니다.
![캡처8](https://user-images.githubusercontent.com/100738553/206859642-814d3507-fce1-450c-87ab-62b6b8eabfa3.PNG)
9. 모델 다운로드한 곳에 들어가 밑에있는 자바스크립트 양식을 복사한 뒤, 바디태그에 붙여넣기 합니다.
![캡처9](https://user-images.githubusercontent.com/100738553/206859793-f5b7f815-52f5-42b9-a458-5941a5710a90.PNG)
10. my_model 폴더를 생성하여 index.html파일을 제외한 나머지 파일들을 넣어줍니다.
![캡처10](https://user-images.githubusercontent.com/100738553/206859814-4a7117b2-79b4-4fdc-982b-b821cf38fec3.PNG)
11. http, https 상태로 index.html파일을 열어 테스트 해줍니다.
![캡처11](https://user-images.githubusercontent.com/100738553/206859839-39b864a8-f4fa-45e6-b2b1-7d6d2f3080b9.PNG)
12. 아래 사진과 같이 안 쓸 명령어를 주석처리를 한 뒤 
if(prediction[0].className == "persimmon" && prediction[0].probability.toFixed(2) == 1.00) {
            labelContainer.childNodes[0].innerHTML = ""}
을 넣고 ""에 알맞은 과일에 대한 설명을 넣어줍니다.
![캡처12](https://user-images.githubusercontent.com/100738553/206859856-f1d0ede9-33e6-463b-9a36-21e4eed8b704.PNG)
13. 저장을 한 뒤 테스트합니다.
![캡처13](https://user-images.githubusercontent.com/100738553/206859928-c15ee01f-256a-440c-b5ef-aab7fbddc6b6.PNG)
14. 아래 사진처럼 url을 복사해서 코딩 전 프로그램을 모바일로도 확인해봅니다.
![캡처14](https://user-images.githubusercontent.com/100738553/206859985-0dbc4c71-5773-45c6-88d1-fec9ad48c234.PNG)

<img src = "https://user-images.githubusercontent.com/100738553/206860004-75ee6c68-d2e3-4d2f-adf9-8fd60b649c0f.jpg" height="500px" width= "400px"></img>

15. https://www.netlify.com/에 들어가 로그인을 한 뒤 tm-my-image-model폴더를 드래그 앤 드롭 해줍니다.
<img src = "https://user-images.githubusercontent.com/100738553/208307961-32a68474-1528-4125-aa09-fc3b10cf1915.PNG" height="500px" width= "400px"></img>

16. deployed를 맞췄다면 왼쪽 상단에 뜬 링크에 들어갑니다.
<img src = "https://user-images.githubusercontent.com/100738553/208307996-caae677c-41e3-4bc8-99b2-85bc5d3c5888.PNG" height="500px" width= "400px"></img>


17. 마무리 테스트를 해줍니다.
<img src = "https://user-images.githubusercontent.com/100738553/208308011-7a66a5ba-f918-442a-8f48-f516fffa0bf0.PNG" height="500px" width= "400px"></img>
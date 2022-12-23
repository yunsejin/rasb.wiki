# teachablemachine을 활용한 과일도감
1. https://teachablemachine.withgoogle.com/에 접속합니다.<br><br>
<img src = "https://user-images.githubusercontent.com/100738553/206859398-ff6bd789-87b5-49ea-bb05-487938e66728.PNG"></img><br><br>
2. 이미지프로젝트에 접속합니다.<br><br>
![캡처1](https://user-images.githubusercontent.com/100738553/206859424-e1eaa789-5ed9-49af-8667-a2c7e12f2f60.PNG)<br><br>
3. 웹캠을 누르고 디바이스 연동을 허용시킵니다.<br><br>
![캡처2](https://user-images.githubusercontent.com/100738553/206859463-1e6d6823-3a6b-4bfb-8b6c-2b4baac38af9.PNG)<br><br>
4. 학습시킬 과일을 길게 눌러서 녹화하기로 학습시켜줍니다. 저는 바나나,딸기,감,귤,레몬을 학습시켰습니다.<br><br>
![캡처3](https://user-images.githubusercontent.com/100738553/206859480-0b338725-aa86-4947-a4da-d2b2449b3cf3.PNG)<br><br>
5. 각각 과일마다 이름을 바꿔준 뒤에, 모델 학습시키기를 누릅니다.<br><br>
![캡처4](https://user-images.githubusercontent.com/100738553/206859528-0b577d49-d140-4500-bdec-c4caa18c3568.PNG)<br><br>
6. 웹캠과 이미지파일을 활용하여 테스트를 진행해봅니다.<br><br>
![캡처6](https://user-images.githubusercontent.com/100738553/206859580-6ab72109-6eef-437b-9e9c-abbf1ecc4449.PNG)<br><br>
7. 모델 내보내기 클릭 후 모델 다운로드를 해줍니다.<br><br>
![캡처7](https://user-images.githubusercontent.com/100738553/206859618-4ae0fd99-aceb-44cf-8891-3a4f3fb3b062.PNG)<br><br>
8. index.html파일을 생성해줍니다.<br><br>
![캡처8](https://user-images.githubusercontent.com/100738553/206859642-814d3507-fce1-450c-87ab-62b6b8eabfa3.PNG)<br><br>
9. 모델 다운로드한 곳에 들어가 밑에있는 자바스크립트 양식을 복사한 뒤, 바디태그에 붙여넣기 합니다.<br><br>
![캡처9](https://user-images.githubusercontent.com/100738553/206859793-f5b7f815-52f5-42b9-a458-5941a5710a90.PNG)<br><br>
10. my_model 폴더를 생성하여 index.html파일을 제외한 나머지 파일들을 넣어줍니다.<br><br>
![캡처10](https://user-images.githubusercontent.com/100738553/206859814-4a7117b2-79b4-4fdc-982b-b821cf38fec3.PNG)<br><br>
11. http, https 상태로 index.html파일을 열어 테스트 해줍니다.<br><br>
![캡처11](https://user-images.githubusercontent.com/100738553/206859839-39b864a8-f4fa-45e6-b2b1-7d6d2f3080b9.PNG)<br><br>
12. 아래 사진과 같이 안 쓸 명령어를 주석처리를 한 뒤<br><br>
```
if(prediction[0].className == "persimmon" && prediction[0].probability.toFixed(2) == 1.00) {
            labelContainer.childNodes[0].innerHTML = ""}
```
을 넣고 ""에 알맞은 과일에 대한 설명을 넣어줍니다.<br><br>
![캡처12](https://user-images.githubusercontent.com/100738553/206859856-f1d0ede9-33e6-463b-9a36-21e4eed8b704.PNG)<br><br>
13. 저장을 한 뒤 테스트합니다.<br><br>
![캡처13](https://user-images.githubusercontent.com/100738553/206859928-c15ee01f-256a-440c-b5ef-aab7fbddc6b6.PNG)<br><br>
14. 아래 사진처럼 url을 복사해서 코딩 전 프로그램을 모바일로도 확인해봅니다.<br><br>
![캡처14](https://user-images.githubusercontent.com/100738553/206859985-0dbc4c71-5773-45c6-88d1-fec9ad48c234.PNG)<br><br>

<img src = "https://user-images.githubusercontent.com/100738553/206860004-75ee6c68-d2e3-4d2f-adf9-8fd60b649c0f.jpg" height="500px" width= "400px"></img>
<br><br>
15. https://www.netlify.com/에 들어가 로그인을 한 뒤 tm-my-image-model폴더를 드래그 앤 드롭 해줍니다.<br><br>
<img src = "https://user-images.githubusercontent.com/100738553/208307961-32a68474-1528-4125-aa09-fc3b10cf1915.PNG" height="400px" width= "400px"></img>
<br><br>
16. deployed를 맞췄다면 왼쪽 상단에 뜬 링크에 들어갑니다.<br><br>
<img src = "https://user-images.githubusercontent.com/100738553/208307996-caae677c-41e3-4bc8-99b2-85bc5d3c5888.PNG"></img><br><br>

17. 마무리 테스트를 해줍니다.<br><br>
<img src = "https://user-images.githubusercontent.com/100738553/208308011-7a66a5ba-f918-442a-8f48-f516fffa0bf0.PNG"></img><br><br>
# 과일 등급 선정
1. 이번엔 싱싱한 바나나와 오래된 바나나를 학습시켜줍니다.<br><br>
![캡처](https://user-images.githubusercontent.com/100738553/209344445-b6c01cdd-7a1b-4f40-92fe-ac34701a85f0.PNG)<br><br>

2. 위의 5번부터 11번까지 똑같이 해주고 밑의 최종 명령어를 참고하여 과일 등급 판정을 표시합니다.<br><br>

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <div>Teachable Machine Image Model</div>
<button type="button" onclick="init()">Start</button>
<div id="webcam-container"></div>
<div id="label-container"></div>
<script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@1.3.1/dist/tf.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@teachablemachine/image@0.8/dist/teachablemachine-image.min.js"></script>
<script type="text/javascript">
    // More API functions here:
    // https://github.com/googlecreativelab/teachablemachine-community/tree/master/libraries/image

    // the link to your model provided by Teachable Machine export panel
    const URL = "./my_model/";

    let model, webcam, labelContainer, maxPredictions;

    // Load the image model and setup the webcam
    async function init() {
        const modelURL = URL + "model.json";
        const metadataURL = URL + "metadata.json";

        // load the model and metadata
        // Refer to tmImage.loadFromFiles() in the API to support files from a file picker
        // or files from your local hard drive
        // Note: the pose library adds "tmImage" object to your window (window.tmImage)
        model = await tmImage.load(modelURL, metadataURL);
        maxPredictions = model.getTotalClasses();

        // Convenience function to setup a webcam
        const flip = true; // whether to flip the webcam
        webcam = new tmImage.Webcam(200, 200, flip); // width, height, flip
        await webcam.setup(); // request access to the webcam
        await webcam.play();
        window.requestAnimationFrame(loop);

        // append elements to the DOM
        document.getElementById("webcam-container").appendChild(webcam.canvas);
        labelContainer = document.getElementById("label-container");
        for (let i = 0; i < maxPredictions; i++) { // and class labels
            labelContainer.appendChild(document.createElement("div"));
        }
    }

    async function loop() {
        webcam.update(); // update the webcam frame
        await predict();
        window.requestAnimationFrame(loop);
    }

    // run the webcam image through the image model
    async function predict() {
        // predict can take in an image, video or canvas html element
        const prediction = await model.predict(webcam.canvas);
        if(prediction[0].className == "pure" && prediction[0].probability.toFixed(2) >= 0.99) {
            labelContainer.childNodes[0].innerHTML = "A급 입니다."}
        if(prediction[0].className == "pure" && 0.99 >= prediction[0].probability.toFixed(2) >= 0.50) {
            labelContainer.childNodes[0].innerHTML = "B급 입니다."}
        if(prediction[0].className == "pure" && prediction[0].probability.toFixed(2) <= 0.50) {
            labelContainer.childNodes[0].innerHTML = "C급 입니다."}
        if(prediction[0].className == "pure" && prediction[0].probability.toFixed(2) == 0.00) {
            labelContainer.childNodes[0].innerHTML = "D급 입니다."}
        // for (let i = 0; i < maxPredictions; i++) {
        //     const classPrediction =
        //         prediction[i].className + ": " + prediction[i].probability.toFixed(2);
        //     labelContainer.childNodes[i].innerHTML = classPrediction;
        // }
    }
</script>

</body>
</html>
```
![캡처3](https://user-images.githubusercontent.com/100738553/209344732-a6ecd34b-3e2c-4c5b-a3bb-564213e7d123.PNG)<br><br>

3. 마찬가지로 netlify에 들어가 사이트를 업로드한 뒤 테스트해줍니다.<br><br>
![캡처2](https://user-images.githubusercontent.com/100738553/209344841-e1cf0f7c-7eff-4e08-98cc-81c9ab5e9b64.PNG)

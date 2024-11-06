Node-RED를 사용해 USB 카메라를 연결하고 대시보드에 이미지 띄우기.
> 

실습은 week8 실습에 이어서 진행한다.

week8에서는 node-RED에서 DHT11 센서를 사용해 온도와 습도를 입력받고 대시보드에 나타냈다.

- week 8 실습 결과
    
    ![image](https://github.com/user-attachments/assets/777d12a6-5649-464a-90db-1b39975edf2c )
    
    ![image](https://github.com/user-attachments/assets/dbb7e334-7232-4dd1-931b-d6d159714d8c)
    

# 1. Node-RED에서 USB 카메라 사용을 위한 패키지 및 fswebcam 설치

- USB 카메라 연동 npm 패키지 설치
    
    ```csharp
    npm install node-red-contrib-usbcamera
    ```
    

- **fswebcam** 설치
    
    > fswebcam : Node-RED와 USB 카메라를 연동해 이미지를 캡처하기 위한 도구
    > 
    
    ```kotlin
    sudo apt install fswebcam
    ```
    

# 2. 노드 설치 후 설정

Node-RED를 실행한 후 아래의 팔레트들을 ‘install’ 한다.

위에서 ‘usbcamera’ 패키지를 설치한 방법처럼 설치할 수 도 있다.

## - **node-red-contrib-usbcamera**
    
    ![image](https://github.com/user-attachments/assets/88e28bf2-d280-4ec5-8598-594ac216c206)
    
    위에서 설치했으므로 노드 추가 후 아래와 같이 설정한다.
    
    - **‘** ‘File Mode’를 ‘Buffer’ 로 설정
        
        **node-red-contrib-image-output’** 노드에서 Buffer로 이미지를 받아 처리할 것이므로.
        
    
    ![image](https://github.com/user-attachments/assets/2f7cdd9f-19c4-48eb-9eb0-2bec9264df59)
    

## - **node-red-contrib-image-output**
    
    ![image](https://github.com/user-attachments/assets/e9c1128d-a728-489e-b837-8b7619577475)
    
    ![image](https://github.com/user-attachments/assets/0b87577e-a879-4c31-9273-e4398a631ca2)
    
    node-red 플로우 내에서 이미지를 미리보기할 수 있는 출력 노드.
    
    - 사용 방법
        
        이미지 형식(JPG, PNG)를 받아 처리.
        
        - 입력 형식 (우리는 버퍼를 사용할 것임.)
            - **버퍼**: 이미지의 바이너리 데이터 (비트와 바이트)
            - **Base64 인코딩된 문자열**: Base64로 인코딩된 이미지
            - **Jimp 객체**: Jimp 라이브러리로 생성된 이미지 객체
            - **이미지 URL**: 이미지의 URL

## - **node-red-node-base64**
    
    ![image](https://github.com/user-attachments/assets/8061edb9-3fe3-44f1-a483-7011b75e9a16)
    
    ![image](https://github.com/user-attachments/assets/2dc59033-4a28-495e-8389-a166d17eccf4)
    
    이미지를 Base64로 변환해 웹페이지에서 이미지를 텍스트로 쉽게 삽입하고 처리할 수 있음.
    
    ![usbcamera에서 buffer로 입력받은 값을 base64로 변환하게 설정한다.](https://github.com/user-attachments/assets/97eed209-0ed9-4fdd-9b30-59e7a709aa74)

    
    usbcamera에서 buffer로 입력받은 값을 base64로 변환하게 설정한다.
    

- 템플릿 노드를 사용해 HTML 코드 생성
    
    ![image](https://github.com/user-attachments/assets/6c7bfb31-28b0-44ba-a81b-72ba735a6973)
    
    Base64로 변환된 이미지를 HTML 이미지 태그로 표시하기 위해 템플릿 노드를 사용해 HTML 코드를 생성한다.
    
    ![image](https://github.com/user-attachments/assets/ded4026c-0c1a-4080-8dd9-2391aafd9aa1)    
    ```kotlin
    <img src="data:image/jpeg;base64,{{payload}}" alt="Image" style="max-width: 100%;">
    ```
    
    `{{payload}}`를 사용하여 Base64로 인코딩된 이미지를 HTML 이미지 태그의 `src` 속성에 삽입.
    
    이미지가 웹 페이지에 표시되도록 함.
    

- 템플릿 노드를 사용해 위에서 생성한 HTML 코드가 웹페이지에 렌더링 되도록 함.
    
    ![image](https://github.com/user-attachments/assets/905844cd-1aa0-42c5-be1e-616002d18836)
    
    ![image](https://github.com/user-attachments/assets/90f00e39-4b75-4692-a79c-e55c996c78b6)
    
    `ng-bind-html` 지시문을 사용하여 `msg.payload`에 담긴 HTML 코드가 실제로 웹 페이지에 출력되도록 함.
    

# 3. 완성된 node-red flow

![image](https://github.com/user-attachments/assets/58bedbe5-a9ac-4061-8671-f7973d9d70d2)

# 결과 화면

![image](https://github.com/user-attachments/assets/99f82c4c-3f9c-43aa-ba98-e79ffc8a78c1)
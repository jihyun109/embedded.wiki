> 라즈베리 파이4를 사용하여 Node-RED를 이용해 DHT11 실습
> 

## 1. VNC Viewer에서 라즈베리파이 실행 후 터미널에서 Node-RED 실행

`node-red`

## 2. 필요한 팔레트 추가

오른쪽 맨 위 세팅 버튼 → ‘Manage palette’ → ‘Install’

1. dht11 팔레트
    
    ‘dht11’ 검색 → ‘node-redcontrib-dht-sensor’ Install 
    
    팔레트에 dht 센서 노드 추가됨.
    
    ![image](https://github.com/user-attachments/assets/d278f812-9d9d-4c8e-9a9e-9fc8931f8e91)
    
2. dashboard 팔레트
    
    ‘dashboard’ 검색 → ‘node-red-dashboard’ install
    
    팔레트에 대시보드 노드들 추가됨.
    
    ![image](https://github.com/user-attachments/assets/d06a0f1c-795e-417a-b1f5-6f0835f58ff7)
    

## 3. 노드 세팅

- dht 센서 노드 추가
    
    dht11 노드 생성. → ‘Sensor model’ 을 DHT11로 변경 & GPIO 핀 번호 지정(Pin number - 7).
    
    ![image](https://github.com/user-attachments/assets/c297d337-dc29-473c-9a7c-6598af512bf8)
    

- inject 노드 추가
    
    inject 노드를 생성 → 1초에 한번씩 inject 하도록 설정.
    
    ![image](https://github.com/user-attachments/assets/0d1d929e-c89b-4a55-b65b-db38538a9439)
    

- debug 노드 추가
    
    debug 노드 생성 → 메시지 객체를 모두 출력하도록 설정.
    
    ![image](https://github.com/user-attachments/assets/920bc8fd-2233-40f9-bd3a-dace0b00ea0a)
    

- 게이지 대시보드 노드 두 개 추가 (temperature, humidity)
    
    ![image](https://github.com/user-attachments/assets/bc058abc-7a84-40fb-9769-e1b542472581)
    
    현재 위와 같은 상태에서 ‘deploy’ 하면 아래와 같이 디버그창에 msg 객체가 출력됨.
    
    디버그창은 오른쪽 위 버튼을 클릭하면 볼 수 있음.
    
    ![image](https://github.com/user-attachments/assets/08e8092e-69f4-4519-b891-0d0d40423a8f)
    
    위의 출력으로 온도는 payload, 습도는 humidity 필드에 저장되는 것을 확인할 수 있다.
    
    두개의 ‘gauge’ 노드 생성 → 각각 Celsius temperature(섭씨온도), humidity로 지정.
    
    Celsius temperature 노드는 dht11 센서 노드에 직접 연결, humidity 노드는 function 노드를 추가해 msg의 payload에 msg.humidity를 대입하고 return하게해 두 게이지 노드가 온도와 습도를 입력받을 수 있게 한다.
    
    게이지 노드를 생성할 때 그룹과 탭이 없으면 생성해줘야 함.
    
    - Celsius temperature 대시보드 게이지 노드
        
        ![image](https://github.com/user-attachments/assets/d0874062-b7eb-48dc-848c-aeac9bc0ff0b)
        
    - Humidity 대시보드 게이지 노드
        
        ![image](https://github.com/user-attachments/assets/89ababa4-e958-4aea-9d34-0805698f2774)
        
    - function 노드 (msg 객체에서 습도 추출해 msg.payload에 대입
        
        ![image](https://github.com/user-attachments/assets/c8508037-46ff-4ddc-b2ac-de2e87d2d672)
        

## 4. 결과

- 노드 구조도
    
    ![image](https://github.com/user-attachments/assets/d1ef4ae4-169e-4480-bfa0-ede6521ba257)
    
- 대시보드
    
    ![image](https://github.com/user-attachments/assets/d6a76d5c-11e4-4df0-9113-dd2694389a05)
    
    대시보드는 오른쪽 상단 ‘아래 세모’ → ‘dashboard’ → 오른쪽 상단 버튼을 클릭하면 볼 수 있다.
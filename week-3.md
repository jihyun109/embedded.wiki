# week 3 - 라즈베리 파이

# 라즈베리 파이 원격 접속 setting

## 1. 원격 접속 프로그램 설치 (PuTTY, RealVNC Viewer)

PuTTY : https://www.putty.org/

RealVNC Viewer : https://www.realvnc.com/en/connect/download/viewer/

## 2. 라즈베리 파이 인터넷 연결

Mac은 하나의 Wi-Fi 어댑터로 인터넷을 받으면서 동시에 Wi-Fi를 통해 다른 기기와 인터넷을 공유할 수 없기 때문에 USB 테더링을 통해 유선연결로 인터넷을 받는 방법을 수행했다.

### USB 테더링을 통해 라즈베리 파이 인터넷 연결

1. 스마트폰에서 USB 테더링 설정 (iPhone)
    1. iPhone을 Mac 에 USB 케이블로 연결
    2. iPhone에서 **설정** 앱을 열고 **개인용 핫스팟**으로 이동
    3. **개인용 핫스팟 허용**을 활성화
        
        <img src="https://github.com/user-attachments/assets/11f57447-46e1-4b90-a491-8437b1bad0bf" width="200" />


        

1. Mac에서 네트워크 연결 확인
    1. Mac의 **시스템 설정** → **네트워크**로 이동
    2. iPhone USB 연결 선택
        
        <img src="https://github.com/user-attachments/assets/38e22abb-41fa-44fd-8a6d-27b1ec8a2367" width="300" />
        

1. Wi-Fi를 통해 다른 기기로 인터넷 공유
    1. **시스템 설정** →  **일반** → **공유**로 이동
    2. 인터넷 공유 선택
        
        <img src="https://github.com/user-attachments/assets/c1e1f11a-21a5-4551-b4b4-f4edcbf95490" width="300" />
        
    3. **다음을 통해 연결 공유**에서 **iPhone USB** 선택, **다음을 사용하는 기기 대상**에서 **Wi-Fi**를 선택
        
        <img src="https://github.com/user-attachments/assets/fe468e6e-d0c6-419c-b065-994793f345b7" width="300" />
        
    4. **Wi-Fi 옵션 구성** 버튼을 눌러 네트워크 이름, 보안, 암호 등을 설정
        
        <img src="https://github.com/user-attachments/assets/855add8a-adba-47e3-8ec6-c61c8775dd57" width="300" />
        
    5. 인터넷 공유 켜기.
        
        <img src="https://github.com/user-attachments/assets/f60f830f-4de6-4f40-92cf-8380c4bf0fb8" width="300" />
        

## 3. 전원 연결

라즈베리 파이가 인터넷에 연결된 것 확인

<img src="https://github.com/user-attachments/assets/02cabd2c-c8d1-45c4-9d74-52c5ade60b20" width="300" />

## 4. ssh 원격 접속

1. 터미널에 `ssh pi(사용자 이름)@raspberrypi.local`  입력.
2. `yes`  입력.
3. password : 123456789 입력.

<img src="https://github.com/user-attachments/assets/4934f89c-17ab-4a87-93da-cf5cdd467a93" width="300" />

## 5. 라즈베리 파이 원격으로 접속

1. putty 실행 - 터미널에 `putty` 입력.
2. 라즈베리 파이 IP 주소를 입력한 후 open 클릭
    
    <img src="https://github.com/user-attachments/assets/664d02a6-249e-4bbb-8726-30f42b9f4fbc" width="300" />
    

1. id : pi, pw : raspberry 입력
    
    <img src="https://github.com/user-attachments/assets/7086375a-1d29-4040-8592-cf5defa2abfa" width="300" />
    

1. 라즈베리 파이에 접속됨.
    
    <img src="https://github.com/user-attachments/assets/f5262009-14b0-4665-91ee-6084ca2dad48" width="300" />
    

1. 설정하기.
    
    `sudo raspi-config`  입력.
    
    <img src="https://github.com/user-attachments/assets/c12bb1e5-1a48-4a7a-8672-c9b40de73e7d" width="300" />
    
    1. X11 선택 (원격 화면 전송을 기존 방식으로 사용)
        
        Advanced → 06 Wayland → 01 X11 → ok
        
        <img src="https://github.com/user-attachments/assets/6d2629a0-c638-4d0b-ad30-81aa99d5faf0" width="300" />
        
        <img src="https://github.com/user-attachments/assets/f242087e-a0a2-4045-bf36-d4055bee077f" width="300" />
        
        <img src="https://github.com/user-attachments/assets/666dc015-727a-4bf2-ba8c-d51ff1341f21" width="300" />
        
        <img src="https://github.com/user-attachments/assets/9d884ae6-bd77-48f5-9758-b113599c94d0" width="300" />
        
        tab 키로 finish로 이동해 재부팅 해주기
        
        <img src="https://github.com/user-attachments/assets/17bd78f2-9a9a-4189-be39-6d5528020b8f" width="300" />
        
        재부팅 후 다시 네트워크에 연결되면 다시 위의 방법으로 putty 접속
        
    2. VNC enable (VNC 기능 켜기)
        
        `sudo raspi-config` 입력.
        
        Interface Options → VNC → Yes
        
        <img src="https://github.com/user-attachments/assets/da048a60-4ac8-433a-aa43-a1ff1d418dc8" width="300" />
        
        <img src="https://github.com/user-attachments/assets/7f52fdbe-9fe2-4c21-a76a-52463d66fd77" width="300" />
        
        <img src="https://github.com/user-attachments/assets/3350c744-4bf0-4bd2-a577-1300cf51e801" width="300" />
        
    3. VNC 화면 해상도 설정
        
        Display Options → VNC Resolution → 1600x1200
        
        <img src="https://github.com/user-attachments/assets/0432c0d8-5e1d-4d81-9c1a-320b0f648f52" width="300" />
        
        <img src="https://github.com/user-attachments/assets/2de198c9-8508-412f-91af-8128a3a8dfcb" width="300" />
        
        <img src="https://github.com/user-attachments/assets/1e7f1943-a060-4246-a282-4252b6c09560" width="300" />
        
        재부팅.
        

# RealVNC Viewer 로 접속

1. RealVNC Viewer 실행
2. ‘File’ → ‘New connection’
    
    <img src="https://github.com/user-attachments/assets/cabd0611-b371-46f7-89a8-feb0fd6fa678" width="300" />
    

1. VNC Server : 라즈베리 파이 IP 주소, Name 입력
    
    <img src="https://github.com/user-attachments/assets/be6e3847-53dd-4d21-8b99-2bbe5a12744c" width="300" />
    
2. 더블클릭해 접속
    
    <img src="https://github.com/user-attachments/assets/89e0e822-0dec-4b5a-a7d9-71b19afe1974" width="300" />
    
3. Username : pi, Password : raspberry 입력 → ok
    
    <img src="https://github.com/user-attachments/assets/3435249a-1306-40cb-9077-d75b0700e098" width="300" />
    
4. 원격 접속 완료
    
    <img src="https://github.com/user-attachments/assets/b9efe3c4-b1a4-4624-8c3c-583c3b422242" width="300" />
    

재접속 하려면 네트워크 연결하고 VNC Viewer 에서 접속해주면 됨.
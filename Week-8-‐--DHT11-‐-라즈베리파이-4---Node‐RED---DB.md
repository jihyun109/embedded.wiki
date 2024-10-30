> 라즈베리4에서 Node-RED와 mysql을 연동해 DHT11로 입력받은 온습도를 데이터베이스에 저장하는 실습.
> 

## 1. mysql 설치

1. mysql 설치
    
    `sudo apt-get install mariadb-server`
    

1. mysql 실행 후 잘 작동되는지 확인.
    
    `sudoservice mysql start`
    
    `sudo service mysql status`
    
    ![image](https://github.com/user-attachments/assets/34361cbf-d56c-4f68-ac88-1f9944f1ea44){:width="10px"}
    

1. root 계정으로 로그인 후 ‘rasp_dht11’ 데이터베이스 생성.
    1. root 계정으로 로그인
        
        `sudo mysql -u root -p`  password는 그냥 엔터.
        
    
    ![image](https://github.com/user-attachments/assets/a97e6831-5e78-4e8a-9044-08b6597c2f6b)
    
    b. ‘rasp_dht11’ 데이터베이스 생성.
    
    `create database raspi_dht11 default character set UTF8;`
    
    `show databases;` : 생성된 데이터베이스 확인
    
    ![image](https://github.com/user-attachments/assets/bb7bdc64-0dce-4161-95f0-91260a708995)
    

1. collect_data_red 테이블 생성.
    
    `create table collect_data_red (sensor_id varchar(30) not null, time datetime not null, temp_c float, temp_f float, humidity float);`
    
    `show tables;` : 생성된 테이블 확인
    
    ![image](https://github.com/user-attachments/assets/03de2a8a-4fbf-4aff-958c-a1de9f5e9f3a)
    
2. ‘raspi_usr’ 유저 생성 후 ‘raspi_dht11’ 데이터베이스의 모든 권한 부여
    
    `create user 'raspi_usr' identified by 'qwe123';`
    
    `grant all privileges on raspi dht11.* to 'raspi_usr';`
    
    ![image](https://github.com/user-attachments/assets/016b518a-f830-4073-870f-65ece77df88f)
    
    mysql 종료 후 ‘raspi_usr’로 로그인 한 후 ‘raspi_dht11’ 데이터베이스 확인.
    
    `sudo mysql -u raspi_usr -p` → pw 입력.
    
    `show databases;` , `use raspi_dht11;` , `show tables;` 
    
    ![image](https://github.com/user-attachments/assets/93ee73e8-9f4e-47ac-8675-29306eb5b20a)
    

## 2. 라즈베리파이 시스템 시간 한국 시간으로 설정

> 데이터베이스에 데이터를 입력할 때 현재 시간도 입력하기 위해 시스템 시간을 한국 시간으로 설정했다.
> 

1. 라즈베리파이 설정 도구 실행
    
    `sudo raspi-config`
    
2. 아래 루트를 따라가 설정하면 된다.
    
    ![image](https://github.com/user-attachments/assets/94ab379d-83b6-4440-b2bc-722a7cd52202)
    
    ![image](https://github.com/user-attachments/assets/c7dcd85b-5086-4173-aa6e-6845704ddde4)
    
    ![image](https://github.com/user-attachments/assets/70a18ae0-32e6-4612-afd0-1e1fc3ea8cc0)
    
    ![image](https://github.com/user-attachments/assets/1d31a9cb-e324-4cfb-9a6c-f8694985bdaa)
    

설정 후 터미널에서 `date` 명령어를 실행해 시스템 시간을 확인할 수 있다.

![image](https://github.com/user-attachments/assets/4f1de71f-ef95-4647-ac56-91e71bee8b3a)

## 3. Node-RED에서 구축

week7 에서 구축했던 것에서 mysql노드 추가,  function 노드를 데이터베이스에 dht11로 입력받은 값을 insert할 수 있게 수정.

- mysql 노드 추가
    1. 팔레트에 mysql 노드 추가.
        
        ‘node-red-node-mysql’ install
        
        ![image](https://github.com/user-attachments/assets/2235d676-d1e8-4a9a-be0d-7fa501224a67)
        
    2. mysql 노드 추가
        
        database 에 ‘raspi_dht11’ 추가. (아래와 같이)
        
        ![image](https://github.com/user-attachments/assets/8019873e-d59f-40d8-a002-a3bc72600850)
        
        생성한 database 선택.
        
        ![image](https://github.com/user-attachments/assets/e04f30e2-a06f-4e36-b514-e935b9000ae8)
        

- function 노드 수정
    
    `let celsius = msg.payload;
    let fahrenheit =  (celsius * 1.8) + 32;`  → 섭씨온도를 화씨온도로 변환
    `msg.topic = INSERT INTO collect_data_red  (sensor_id, time, temp_c, temp_f, humidity) VALUES ('${msg.sensorid}', NOW(), ${msg.payload}, ${fahrenheit}, ${msg.humidity});
    return msg;`
    
    ![image](https://github.com/user-attachments/assets/801c80f0-ca67-422b-a5b9-c5a08992800e)
    

- 완성된 구조
    
    ![image](https://github.com/user-attachments/assets/42f94e64-3e65-4868-b938-64609ae58719)
    

## 4. 실습 결과

배포(’deploy’) 한 후 mysql에서 database에 데이터들이 입력되어있는지 확인.

`select * from collect_data_red;`

![image](https://github.com/user-attachments/assets/632bfdbb-be34-4d3f-bef1-3272910a35c5)

![image](https://github.com/user-attachments/assets/ee9a642c-accd-4e08-80d8-cd48522f6096)

![image](https://github.com/user-attachments/assets/a2c58c19-ec75-43d3-9f9a-6da1889e72de)
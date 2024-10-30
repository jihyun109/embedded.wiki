> 라즈베리4에서 Node-RED와 mysql을 연동해 DHT11로 입력받은 온습도를 데이터베이스에 저장하는 실습.
> 

## 1. mysql 설치

1. mysql 설치
    
    `sudo apt-get install mariadb-server`
    

1. mysql 실행 후 잘 작동되는지 확인.
    
    `sudoservice mysql start`
    
    `sudo service mysql status`
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/71eb27c6-3a67-45ee-8c0a-5ef5b6e8a2cd/85e5f8ae-513c-4041-a960-f99eba7da00c/65700688-a6ce-4bfb-9c45-9ac6d5cf743b.png)
    

1. root 계정으로 로그인 후 ‘rasp_dht11’ 데이터베이스 생성.
    1. root 계정으로 로그인
        
        `sudo mysql -u root -p`  password는 그냥 엔터.
        
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/71eb27c6-3a67-45ee-8c0a-5ef5b6e8a2cd/dd4e98db-1003-4dfd-8961-c278547433e2/d356e616-0620-4119-8ba8-af75199da288.png)
    
    b. ‘rasp_dht11’ 데이터베이스 생성.
    
    `create database raspi_dht11 default character set UTF8;`
    
    `show databases;` : 생성된 데이터베이스 확인
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/71eb27c6-3a67-45ee-8c0a-5ef5b6e8a2cd/37c91751-b780-40ba-a589-a2aca844c44b/065751fa-ffec-4473-9d61-9043eefc1a2c.png)
    

1. collect_data_red 테이블 생성.
    
    `create table collect_data_red (sensor_id varchar(30) not null, time datetime not null, temp_c float, temp_f float, humidity float);`
    
    `show tables;` : 생성된 테이블 확인
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/71eb27c6-3a67-45ee-8c0a-5ef5b6e8a2cd/d5f53d30-7ea1-4e75-b41f-315759fbb946/b7a1d9a6-77a3-4c72-9857-0231efc35829.png)
    
2. ‘raspi_usr’ 유저 생성 후 ‘raspi_dht11’ 데이터베이스의 모든 권한 부여
    
    `create user 'raspi_usr' identified by 'qwe123';`
    
    `grant all privileges on raspi dht11.* to 'raspi_usr';`
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/71eb27c6-3a67-45ee-8c0a-5ef5b6e8a2cd/809facf6-579d-47c3-b42c-0cef55c8755c/08eac646-5a5f-4c20-99d3-efb6deedebf6.png)
    
    mysql 종료 후 ‘raspi_usr’로 로그인 한 후 ‘raspi_dht11’ 데이터베이스 확인.
    
    `sudo mysql -u raspi_usr -p` → pw 입력.
    
    `show databases;` , `use raspi_dht11;` , `show tables;` 
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/71eb27c6-3a67-45ee-8c0a-5ef5b6e8a2cd/ff1b3a08-1b4c-4039-a840-c0d2ac06cd59/7b8279e2-c7d6-462e-bab1-62a3b48a3e88.png)
    

## 2. 라즈베리파이 시스템 시간 한국 시간으로 설정

> 데이터베이스에 데이터를 입력할 때 현재 시간도 입력하기 위해 시스템 시간을 한국 시간으로 설정했다.
> 

1. 라즈베리파이 설정 도구 실행
    
    `sudo raspi-config`
    
2. 아래 루트를 따라가 설정하면 된다.
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/71eb27c6-3a67-45ee-8c0a-5ef5b6e8a2cd/bd11c393-4369-4049-890c-81aa3ccd337a/7375f385-081b-4a16-a986-bc06252766b6.png)
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/71eb27c6-3a67-45ee-8c0a-5ef5b6e8a2cd/28a7af49-7210-424b-abaa-2d6db8683059/903fbd84-354d-4764-8739-7ff2228fce41.png)
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/71eb27c6-3a67-45ee-8c0a-5ef5b6e8a2cd/c82ed858-f2e6-4dbe-809a-a269e7813ae1/82b3e42e-8f03-4d93-94ab-f646446c8d98.png)
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/71eb27c6-3a67-45ee-8c0a-5ef5b6e8a2cd/9db51fb9-c23b-4e8f-a35d-dd7f926517ee/20f9c082-094d-4910-806b-99ff3a53fe3e.png)
    

설정 후 터미널에서 `date` 명령어를 실행해 시스템 시간을 확인할 수 있다.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/71eb27c6-3a67-45ee-8c0a-5ef5b6e8a2cd/2a9f9453-1d09-46c0-ad53-913d29b100ce/417fc8e4-2504-4f43-bcf4-3a607a877c32.png)

## 3. Node-RED에서 구축

week7 에서 구축했던 것에서 mysql노드 추가,  function 노드를 데이터베이스에 dht11로 입력받은 값을 insert할 수 있게 수정.

- mysql 노드 추가
    1. 팔레트에 mysql 노드 추가.
        
        ‘node-red-node-mysql’ install
        
        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/71eb27c6-3a67-45ee-8c0a-5ef5b6e8a2cd/10ee5323-7e90-4d12-ad69-182ead841e53/dafd663f-bca9-4bbd-bebd-5b729ce71f5e.png)
        
    2. mysql 노드 추가
        
        database 에 ‘raspi_dht11’ 추가. (아래와 같이)
        
        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/71eb27c6-3a67-45ee-8c0a-5ef5b6e8a2cd/5744ca2f-6d06-44d6-9b44-a4728e4929d9/78f24c69-f021-4bc3-b911-d107fb3ba76e.png)
        
        생성한 database 선택.
        
        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/71eb27c6-3a67-45ee-8c0a-5ef5b6e8a2cd/1a491a53-42cd-4d66-9ca0-5a76ab47124a/f898aa9b-6f52-411a-830c-53a41bb5d8f4.png)
        

- function 노드 수정
    
    `let celsius = msg.payload;
    let fahrenheit =  (celsius * 1.8) + 32;`  → 섭씨온도를 화씨온도로 변환
    `msg.topic = INSERT INTO collect_data_red  (sensor_id, time, temp_c, temp_f, humidity) VALUES ('${msg.sensorid}', NOW(), ${msg.payload}, ${fahrenheit}, ${msg.humidity});
    return msg;`
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/71eb27c6-3a67-45ee-8c0a-5ef5b6e8a2cd/2b96bc95-010d-47fe-8f46-2fef42ea7b34/e6f95ac4-dbc6-4a42-876c-7dde88de7352.png)
    

- 완성된 구조
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/71eb27c6-3a67-45ee-8c0a-5ef5b6e8a2cd/0cae9dbc-b6ef-4ff4-9ca8-10f4aae53db1/b35093d7-1d1d-4e62-a38f-c2fd676883b9.png)
    

## 4. 실습 결과

배포(’deploy’) 한 후 mysql에서 database에 데이터들이 입력되어있는지 확인.

`select * from collect_data_red;`

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/71eb27c6-3a67-45ee-8c0a-5ef5b6e8a2cd/01827e92-4d0e-4238-806f-5cf553765667/96a59003-ece7-4cb5-9cb3-e266c68f1815.png)

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/71eb27c6-3a67-45ee-8c0a-5ef5b6e8a2cd/8a74b02f-b4c4-4220-af64-32230dfeedcc/2166d738-46c6-4486-8af1-299490e9f607.png)

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/71eb27c6-3a67-45ee-8c0a-5ef5b6e8a2cd/bbdd5b25-280f-475d-b2ae-3ecbb5dea907/bcb33369-809e-4950-878d-e94852f3473a.png)
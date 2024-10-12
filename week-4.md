<h1>PCIe</h1>
<blockquote>
<p>Peripheral Component Interconnect Express
고속 데이터 전송을 위한 직렬 통신 인터페이스.
컴퓨터와 외부 하드웨어 장치 간의 연결을 가능하게 함.</p>
</blockquote>
<ul>
<li>
<p>사용 용도</p>
<p>고성능 그래픽카드, NVMe SSD, 네트워크 카드 등 다양한 장치 연결</p>
</li>
</ul>
<h3>Raspberry Pi에서의 PCIe</h3>
<ul>
<li>
<p>Raspberry Pi 4와 그 이상의 모델에서 PCIe 레인 제공.</p>
<p>기본적으로는 USB 포트로 활용되지만, 특정 보드에서는 PCIe 슬롯으로 전환 가능</p>
</li>
<li>
<p>Raspberry Pi Compute Module 4 (CM4)</p>
<ul>
<li>풀사이즈 라즈베리파이에서 직접 PCIe 슬롯 제공은 없지만 CM4에서 PCIe 지원.</li>
<li>PCIe 2.0 x1 레인 사용 가능 (단일 레인, 최대 5Gbps)</li>
</ul>
</li>
</ul>
<h1>GPIO</h1>
<blockquote>
<p>General Purpose Input/Output
전자 회로와의 상호작용을 위한 범용 핀.
디지털 신호를 입력받거나 출력할 수 있음.
3.3V 로직으로 작동.</p>
</blockquote>
<h3>GPIO 핀</h3>
<p><img src="https://github.com/user-attachments/assets/417b7cd2-fa24-4f1d-93b2-a9f3164897fc" width="300" /></p>
<ul>
<li>
<p>Physical Pin Numbering</p>
<p>실제 보드에서의 핀 번호</p>
</li>
<li>
<p>BCM Numbering</p>
<p>Broadcom SoC에서 정의된 핀 번호</p>
</li>
<li>
<p>3.3V핀과 5V 핀</p>
<p>전원 공급</p>
</li>
<li>
<p>GND 핀</p>
<p>접지</p>
</li>
<li>
<p>GPIO 핀</p>
<p>데이터 입력/출력 제어</p>
</li>
</ul>
<h2>주요 기능</h2>
<ul>
<li>
<p>입력</p>
<p>스위치 등 외부 장치로부터 신호 수신</p>
</li>
<li>
<p>출력</p>
<p>LED 같은 장치 제어</p>
</li>
<li>
<p>PWN</p>
<p>서보 모터와 같은 장치의 속도 및 위치 제어</p>
</li>
<li>
<p>I2C, SPI, UART</p>
<p>통신 프로토콜을 사용한 외부 장치와의 데이터 교환</p>
</li>
</ul>
<h2>GPIO 제어 방식</h2>
<ul>
<li>
<p>Phython tkdyd</p>
<p>RPi, GPIO 라이브러리로 핀 제어 가능</p>
</li>
<li>
<p>C/C++, Scratch, Node.js 등도 사용 가능</p>
</li>
</ul>
<h1>I2C, SPI, UART 통신 프로토콜</h1>
<blockquote>
<p>라즈베리파이에서 지원하는 직렬 통신 프로토콜들
외부 센서, 디스플레이, 마이크로컨트롤러와 같은 장치와 통신할 때 사용됨.</p>
</blockquote>
<h2>I2C</h2>
<blockquote>
<p>Inter-Integrated Circuit</p>
</blockquote>
<p><img src="https://github.com/user-attachments/assets/989cf94a-b8e8-4565-b460-8cd14f279ea2" width="500" /></p>
<ul>
<li>
<p>특징</p>
<ul>
<li>
<p>마스터-슬레이브 방식의 양방향 통신</p>
</li>
<li>
<p>핀이 적음</p>
<p>두 개의 라인으로 여러 장치를 연결 (SDA: 데이터, SCL: 클럭)</p>
</li>
<li>
<p><strong>속도</strong> : 기본 속도는 100kHz, 최대 3.4MHz</p>
</li>
<li>
<p><strong>주소</strong> : 각 슬레이브 장치는 고유한 주소를 가짐</p>
</li>
</ul>
</li>
<li>
<p>활용</p>
<p>온도 센서, RTC(Real Time Clock), LCD 디스플레이 등</p>
</li>
<li>
<p>통신 구조</p>
<ul>
<li><strong>마스터</strong> : 클럭을 제공하고 데이터를 요청하거나 전송</li>
<li><strong>슬레이브</strong> : 요청에 따라 데이터를 제공하거나 수신</li>
</ul>
</li>
<li>
<p>예제 (온도 센서 읽기)</p>
<pre><code class="language-python">import smbus
bus = smbus.SMBus(1)
address = 0x48
temp = bus.read_byte_data(address, 0)
print(f&quot;Temperature: {temp}°C&quot;)
</code></pre>
</li>
</ul>
<h2>SPI</h2>
<blockquote>
<p>Serial Peripheral Interface</p>
</blockquote>
<p><img src="https://github.com/user-attachments/assets/9c0ff531-2865-47a1-957a-b8e45968a163" width="300" /></p>
<ul>
<li>
<p>특징</p>
<ul>
<li>마스터-슬레이브 방식의 동기식 통신</li>
<li><strong>빠른 속도 :</strong> MHz 단위의 빠른 데이터 전송 (최대 10MHz 이상)</li>
<li><strong>다중 장치 연결</strong> : 각각의 슬레이브는 CS(Chip Select) 핀을 통해 선택됨.</li>
</ul>
</li>
<li>
<p>4개의 주요 핀</p>
<ul>
<li>
<p>MOSI (Master Out Slave In)</p>
<p>마스터에서 슬레이브로 데이터 전송</p>
</li>
<li>
<p>MISO (Master In Slave Out)</p>
<p>슬레이브에서 마스터로 데이터 전송</p>
</li>
<li>
<p>SCK(Serial Clock)</p>
<p>마스터가 제공하는 클럭 신호</p>
</li>
<li>
<p>CS (Chip Select)</p>
<p>슬레이브 장치를 선택</p>
</li>
</ul>
</li>
<li>
<p>사용 예시</p>
<p>고해상도 디스플레이, SD 카드, DAC(디지털-아날로그 변환기)</p>
</li>
</ul>
<pre><code class="language-python">import spidev
spi = spidev.SpiDev()
spi.open(0, 0)
adc_value = spi.xfer2(1, (0) &lt;&lt; 4, 0])
print(adc_value)
</code></pre>
<h2>UART</h2>
<blockquote>
<p>Universal Asynchronous Receiver Transmitter</p>
</blockquote>
<p><img src="https://github.com/user-attachments/assets/cc1d3916-b0fb-4758-896f-51304393bc5f" width="400" /></p>
<ul>
<li>
<p>특징</p>
<ul>
<li>
<p>비동기식 직렬 통신</p>
</li>
<li>
<p>단일 장치 간 통신</p>
<p>두 장치 간의 직렬 통신, 마스터-슬레이브 개념 없음.</p>
</li>
<li>
<p>핀이 적음 : TX(전송), RX(수신) 두 개의 핀만 사용</p>
</li>
<li>
<p>속도 : 전송 속도(baud rate)는 양쪽에서 동일하게 설정해야 함.</p>
</li>
</ul>
</li>
<li>
<p>활용</p>
<p>시리얼 콘솔, GPS 모듈, 블루투스 모듈</p>
</li>
<li>
<p>통신 구조</p>
<ul>
<li>TX (Transmit) : 데이터를 전송하는 핀</li>
<li>RX (Receive) : 데이터를 수신하는 핀</li>
</ul>
</li>
<li>
<p>예제 (GPS 모듈 데이터 읽기)</p>
<pre><code class="language-python">import serial
ser = serial.Serial('/dev/ttyAMA0', 9660)
data = ser.readline()
print(data)
</code></pre>
</li>
</ul>
<h2>I2C, SPI, UART 비교</h2>

  | SPI | I2C | UART
-- | -- | -- | --
속도 | 빠름 | 중간 | 느림
복잡성 | 가장 복잡 | 간단. | 간단. (점대점)
필요한 핀 수 | 4개 이상 (SCK, MISO, MOSI, SS) | 2개 (SDA, SCL) | 2개 (TX, RX)
장치 수 | 여러 슬레이브 가능. 1 : N 통신 | 여러 슬레이브 가능. N : N 통신 | 1 : 1 통신
동기/비동기 | 동기 | 동기 | 비동기
이중 통신 | 전이중 | 반이중 | 전이중
전송 거리 | UART 대비 짧음 | UART 대비 짧음 | 김
활용 사례 | 고속 디스플레이, 데이터 로깅 장치 등 | 온도 센서, 압력 센서, 액정 디스플레이 등 | 블루투스 모듈, GPS, 시리얼 통신 장치 등


<h2>Raspberry Pi에서 I2C, SPI, UART 활성화</h2>
<ul>
<li>
<p>사용설정</p>
<pre><code class="language-sql">sudo raspi-config
</code></pre>
<p>통신 프로토콜 활성화 가능</p>
</li>
<li>
<p>Python 라이브러리</p>
<p>smbus, spidev, pySerial 라이브러리로 통신 구현 가능.</p>
</li>
</ul>
<h1>LED</h1>
<h2>LED 극성 확인 방법</h2>
<p>양극(Anode)에 +, 음극(Cathode)에 -를 연결해야함.</p>
<h3>1. LED 다리 길이로 구별</h3>
<p>긴 쪽이 애노드(+) 짧은쪽이 캐소드(-)</p>
<h3>2. LED 테두리의 평평함으로 구별</h3>
<p><img src="https://github.com/user-attachments/assets/cf852ba3-1aa3-4937-9f15-1eeac615f710" width="200" /></p>
<h3>3. LED 내부 구조로 구별</h3>
<p><img src="https://github.com/user-attachments/assets/9bc48c08-3329-4ecb-93b4-3194c2fd8d0c" width="200" /></p>
<h2>LED 직렬 저항 계산법</h2>
<p><img src="https://github.com/user-attachments/assets/218ad3bc-ccd2-428e-acbe-852a46fcb692" width="200" /></p>
<h1>브레드 보드(Bread Board)</h1>
<p>전자 부품을 연결해 회로를 연결할 수 있는 보드</p>
<p>납땜을 하지 않고 부품의 재사용이 쉬워 테스트제품을 제작할 떄 자주 쓰임.</p>
<h2>구성</h2>
<p><img src="https://github.com/user-attachments/assets/e985910b-67b0-4336-9014-b40c95b340b1" width="200" /></p>
<ul>
<li>
<p>연결부</p>
<ul>
<li>
<p>5칸씩 세로로 연결되어 있음.</p>
<img src="https://github.com/user-attachments/assets/d7de9408-e4a8-476b-b34c-072d7da81080" width="200" />
</li>
</ul>
</li>
<li>
<p>전원부</p>
<p><img src="https://github.com/user-attachments/assets/718bdeaf-ac09-4236-8127-a1ac3b4b7687" width="200" /></p>
<ul>
<li>가로로 한 라인이 모두 연결되어있음.</li>
</ul>
</li>
<li>
<p>브레드 보드 연결도</p>
<p><img src="https://github.com/user-attachments/assets/95a1ec3b-5708-4885-9c77-00dfbfe72e80" width="200" /></p>
</li>
</ul>
<h1>LED 실습</h1>
<h2>실습 1</h2>
<ol>
<li>회로 구성</li>
</ol>
<p><img src="https://github.com/user-attachments/assets/5f515111-2d06-4dc5-aae4-b07ff22e3a19" width="200" /></p>
<p><img src="https://github.com/user-attachments/assets/b8097ecd-ed85-4725-9a47-61da3298aeb0" width="200" /></p>
<ol>
<li>
<p>소스 코드 작성</p>
<pre><code class="language-python">from gpiozero import LED
led = LED(12) # LED 핀 OUTPUT 지정: GPIO 12
# 무한 반복
while True:
number_input = int (input( &quot; Enter 0 or 1: &quot; ) ) # 코드 실행 시 Enter 0 or 1 : 출 력
if number_input = = 1 : # 1 입력 시 LED ON
led.on()
print(P1 on -&gt; led1 on')
if number_input == 0: # 0 입력 시 LED OFF
led.off()
print('P1 off -&gt; led1 off')
</code></pre>
</li>
<li>
<p>터미널에서 실행</p>
<p><code>python3 gpio.py // 파일명</code></p>
</li>
</ol>
<ul>
<li>실습 영상</li>
</ul>
<p><a href="https://drive.google.com/file/d/1_b6m-_2lroaypKbeI0bc-7UF2wzU61cz/view?usp=sharing"><a href="https://drive.google.com/file/d/1_b6m-_2lroaypKbeI0bc-7UF2wzU61cz/view?usp=sharing">https://drive.google.com/file/d/1_b6m-_2lroaypKbeI0bc-7UF2wzU61cz/view?usp=sharing</a></a></p>
<h2>실습 2 - 풀업(Pull-up)</h2>
<ul>
<li>
<p>플로팅(floating) 현상</p>
<p>저항을 사용하지 않아서 신호가 0(LOW)와 1(HIGH) 사이에 애매한 위치에 떠 있어 발생하는 현상.</p>
<p>이 현상은 오작동이나 예기치 않은 동작을 유발할 수 있음.</p>
<p>플로팅 현상을 없애기 위해 풀업 저항 또는 풀다운 저항을 사용해야함.</p>
</li>
<li>
<p>풀업 저항</p>
<p><img src="https://github.com/user-attachments/assets/fc666e80-eeef-4412-afb7-7ace433ed469" width="200" /></p>
<p>저항을 전원쪽에 붙여줘서 플로팅 현상을 해결하는 방법.</p>
<p>입력 핀을 HIGH(1) 상태로 유지하기 위해 전원과 연결되는 저항을 의미함</p>

- **작동 원리**:
    - **스위치가 열려(off)** 있을 때:
        - 전류는 전원에서 IO 핀으로 흐름.
        - IO 핀의 값은 **HIGH(1)**로 유지됨.
    - **스위치가 닫혀(on)** 있을 때:
        - 전류는 스위치에서 그라운드 쪽으로 흐름.
        - IO 핀의 값은 **LOW(0)**로 변함.

<ol>
<li>회로 구성</li>
</ol>
<p><img src="https://github.com/user-attachments/assets/a79cf0cd-fe04-44a5-82e8-77ed4d748811" width="200" /></p>
<p><img src="https://github.com/user-attachments/assets/36aa973d-15c9-43db-9442-9e04ecfccae4" width="200" /></p>
<ol>
<li>
<p>소스 코드 작성</p>
<pre><code class="language-python">from gpiozero import LED
from gpiozero import Button
from time import sleep

led = LED(21) # LED 핀 OUTPUT 지정: GPIO 21
switch = Button(20) # 스위치 핀 INPUT 지정: GPIO 20
pullup = LED(16) # 풀업 핀 OUTPUT 지정: GPIO 16

while True:
	pullup.on() # 풀업 '1' 상태 유지
	sleep(0.5) # 0.5초 딜레이
	
	if switch.is_pressed: # 스위치를 누르고 있으면 LED ON
		led.on()
		print(&quot;switch: on&quot;)
	else: # 스위치에서 손을 뗴면 LED OFF
		led.off()
		print(&quot;switch: off&quot;)
</code></pre>
</li>
<li>
<p>터미널에서 실행</p>
</li>
<li>
<p>실습 영상</p>
<p><a href="https://drive.google.com/file/d/1n5B5f0e17WyTzucZeE5CYY_cef-3Y68b/view?usp=sharing"><a href="https://drive.google.com/file/d/1n5B5f0e17WyTzucZeE5CYY_cef-3Y68b/view?usp=sharing">https://drive.google.com/file/d/1n5B5f0e17WyTzucZeE5CYY_cef-3Y68b/view?usp=sharing</a></a></p>
</li>
</ol>
<h2>실습 3 - 풀다운 (Pull-down)</h2>
- **정의**: 풀다운 저항은 입력 핀을 **LOW(0)** 상태로 유지하기 위해 그라운드와 연결되는 저항을 의미함.
<p><img src="https://github.com/user-attachments/assets/527c7c19-81ed-45cf-819f-9e4da8b048da" width="200" /></p>


- **작동 원리**:
    - **스위치가 열려(off)** 있을 때:
        - 전류는 IO 핀에서 그라운드 쪽으로 흐름.
        - IO 핀의 값은 **LOW(0)**로 유지됨.
    - **스위치가 닫혀(on)** 있을 때:
        - 전류는 전원에서 IO 핀으로 흐름.
        - IO 핀의 값은 **HIGH(1)**로 변함.


<ol>
<li>회로 구성</li>
</ol>
<p><img src="https://github.com/user-attachments/assets/603fc98c-8491-4b03-972d-3a572f421d34" width="200" /></p>
<p><<img src="https://github.com/user-attachments/assets/47e801e3-a8f0-4433-a9dc-65b89e34af84" width="200" />></p>
<ol>
<li>
<p>소스코드 작성</p>
<pre><code class="language-python">from gpiozero import LED
from gpiozero import Button
from time import sleep

led = LED(21) # LED 핀 OUTPUT 지정: GPIO 21
switch = Button(20) # 스위치 핀 INPUT 지정: GPIO 20
pulldown = LED(16) # 풀다운 핀 OUTPUT 지정: GPIO 16

#무한반복
while True:
	pulldown.off() # 풀다운 '0' 유지
	sleep(0.5) # 0.5초 딜레이
	
	if switch.is_pressed: # 버튼을 누르지 않을 시 LED OFF
		led.off()
		print(&quot;switch: off&quot;)
	else: # 버튼을 누르고 있을 때 LED ON
		led.on()
		print(&quot;switch: on&quot;)
</code></pre>
</li>
<li>
<p>터미널로  실행</p>
</li>
<li>
<p>실습 영상</p>
<p><a href="https://drive.google.com/file/d/1nJhO_DxIyyHJY0jKO01iViaIUBQBpMfy/view?usp=sharing"><a href="https://drive.google.com/file/d/1nJhO_DxIyyHJY0jKO01iViaIUBQBpMfy/view?usp=sharing">https://drive.google.com/file/d/1nJhO_DxIyyHJY0jKO01iViaIUBQBpMfy/view?usp=sharing</a></a></p>
</li>
</ol>
<!-- notionvc: a83ac5c1-6e21-4f61-9073-08f33fc48b54 -->
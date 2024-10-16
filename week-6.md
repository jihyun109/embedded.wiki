<h1>전자 회로</h1>
<ul>
<li>어떠한 신호를 원하는 형태로 제어하고, 처리하는 시스템.</li>
<li>모든 전자기기에 들어있음.</li>
<li>다양한 부품들로 신호를 조작하고 변환해 전자 기기를 동작시킴.</li>
</ul>
<h2>전압과 전류</h2>
<ul>
<li>전자기기들은 전원 장치를 이용해 전압과 전류를 공급함으로써 작동.</li>
</ul>
<h3>전압</h3>
<p>전기를 공급하기 위해 사용되는 전기적 차이. [단위: 볼트(V)]</p>
<h3>전류</h3>
<p>흐르는 전기의 양. 전압에 의해 유도됨. [단위: 암페어(A)]</p>
<h2>옴의 법칙</h2>
<p>전압(V), 전류(I), 저항(R) 간의 관계를 설명하는 법칙.</p>
<p><img src="https://github.com/user-attachments/assets/db66c693-0f9c-48d4-a0db-0797a42b49ae" width="200" /></p>
<h2>아날로그 신호와 디지털 신호</h2>
<ul>
<li>
<p>전자 신호 : 전자기기나 전기 회로에서 전달되는 신호. 전기적인 정보를 나타내는 것.</p>
</li>
<li>
<p>전자 신호의 두 형태</p>
<ul>
<li>
<p><strong>아날로그 신호</strong></p>
<p>연속적인 값으로 표시되는 신호. 실제 환경에서 얻은 데이터를  처리하는데 주로 사용.</p>
<ul>
<li>
<p>특징</p>
<p>연속 신호, 사인파</p>
</li>
<li>
<p>ex</p>
<p>소리, 아날로그 시계, 온도계</p>
</li>
</ul>
</li>
<li>
<p><strong>디지털 신호</strong></p>
<p>이산적인 값으로 표현되는 신호. 0, 1로 구성된 비트(bit) 형태로 정보 전달. 컴퓨터, 휴대폰 데이터를 처리하는데 사용.</p>
<ul>
<li>
<p>특징</p>
<p>이산 신호, 구형파</p>
</li>
<li>
<p>ex</p>
<p>컴퓨터, 휴대폰</p>
</li>
</ul>
</li>
</ul>
</li>
</ul>
<h2>직류와 교류</h2>
<ul>
<li>
<p><strong>직류(Direct Current)</strong></p>
<p>전압의 크기와 방향이 일정하게 유지되는 전류의 형태.</p>
<ul>
<li>
<p>ex</p>
<p>건전지, 라즈베리파이에서 사용하는 전류 등</p>
</li>
</ul>
</li>
<li>
<p>교류 (Alternating Current)</p>
<p>시간에 따라 전압의 크기와 방향이 주기적으로 변하는 전류의 형태.</p>
<p>가정에서 사용하는 전기.</p>
</li>
</ul>
<h2>전압 분배 법칙</h2>
<ul>
<li>
<p>저항이 1개인 폐회로 (단일 저항 회로)</p>
<ul>
<li>
<p><strong>옴의 법칙 (V = IR)</strong> 에 따르면, 저항이 1개인 회로에서 저항에 걸리는 전압은 전체 회로에 걸리는 전압과 같음.</p>
</li>
<li>
<p>회로 예시:</p>
<ul>
<li>
<p>저항: 10Ω</p>
</li>
<li>
<p>전원: 5V</p>
</li>
<li>
<p><strong>전류 계산</strong></p>
<p>$I=RV=10Ω5V=0.5A$</p>
<p>$I=VR=5V10Ω=0.5AI = \frac{V}{R} = \frac{5V}{10\Omega} = 0.5A$</p>
</li>
</ul>
</li>
<li>
<p>이 경우 저항에 걸리는 전압은 5V (전체 전압과 동일).</p>
</li>
</ul>
</li>
<li>
<p>저항이 2개인 폐회로 (직렬 저항 회로)</p>
<ul>
<li>저항이 2개 이상인 회로에서는 각 저항에 걸리는 전압이 저항 값에 비례하여 분배됨.</li>
<li><strong>전류는 일정</strong>하며, 각 저항에 걸리는 전압의 합은 전체 전압과 같음.</li>
<li>회로 예시:
<ul>
<li>
<p>저항1: 4Ω</p>
</li>
<li>
<p>저항2: 6Ω</p>
</li>
<li>
<p>전원: 5V</p>
</li>
<li>
<p><strong>전체 전류 계산</strong>:</p>
<p>$I=RtotalV=4Ω+6Ω5V=0.5A$</p>
<p>$I=VRtotal=5V4Ω+6Ω=0.5AI = \frac{V}{R_{\text{total}}} = \frac{5V}{4\Omega + 6\Omega} = 0.5A$</p>
</li>
<li>
<p><strong>저항 4Ω에 걸리는 전압</strong></p>
<p>$V=I×R=0.5A×4Ω=2V$</p>
<p>$V=I×R=0.5A×4Ω=2VV = I \times R = 0.5A \times 4\Omega = 2V$</p>
</li>
<li>
<p><strong>저항 6Ω에 걸리는 전압</strong></p>
<p>$V=I×R=0.5A×6Ω=3V$</p>
<p>$V=I×R=0.5A×6Ω=3VV = I \times R = 0.5A \times 6\Omega = 3V$</p>
</li>
<li>
<p><strong>결론</strong></p>
<p>각 저항에 걸리는 전압은 각각 2V, 3V이며, 그 합은 전체 전압 5V와 일치.</p>
</li>
</ul>
</li>
</ul>
</li>
</ul>
<h3>요약</h3>
<ul>
<li>저항이 하나인 경우 전압은 그대로 저항에 걸리며,</li>
<li>저항이 여러 개인 경우 각 저항에 걸리는 전압은 저항 값에 비례하여 나눠짐.</li>
<li>전류는 모든 저항에서 동일하게 흐름.</li>
</ul>
<h2>PWM (Pulse Width Modulation, 펄스 폭 변조)</h2>
<p>펄스의 폭을 조절하는 제어 방법.</p>
<p>주로 LED의 밝기를 조절하거나 모터의 출력을 조절할 때 사용.</p>
<p>일정한 주기 동안 On/Off를 반복해 Duti Cycle 조절해 원하는 출력을 조절하는 방법.</p>
<ul>
<li>Duty Cycle: ON이 되어있는 시간</li>
</ul>
<h1>전자 부품</h1>
<h3>전자 회로의 기본 요소</h3>
<p>전자 회로는 다양한 소자들로 구성되며, 소자는 크게 <strong>수동 소자</strong>와 <strong>능동 소자</strong>로 분류됨.</p>
<h3>수동 소자와 능동 소자</h3>
<ul>
<li><strong>수동 소자</strong>: 외부 전원 없이 동작하며, 에너지를 저장하거나 소모하는 소자. 예: 저항, 커패시터, 인덕터</li>
<li><strong>능동 소자</strong>: 외부 전원이 필요하며, 전류나 전압을 증폭하거나 스위칭하는 소자. 예: 트랜지스터, 다이오드</li>
</ul>
<h3>저항 읽는 법</h3>
<p>저항의 저항 값은 <strong>옴(Ω)</strong> 단위로 표시되며, 일반적으로 <strong>색상 코드</strong>를 사용하여 나타냄.</p>
<ul>
<li>
<p>4색 띠 저항 읽는 법</p>
<ol>
<li><strong>첫 번째 띠</strong>: 10의 자리 수</li>
<li><strong>두 번째 띠</strong>: 1의 자리 수</li>
<li><strong>세 번째 띠</strong>: 10의 배수</li>
<li><strong>네 번째 띠</strong>: 허용 오차</li>
</ol>
</li>
<li>
<p>5색 띠 저항 읽는 법</p>
<ol>
<li><strong>첫 번째 띠</strong>: 100의 자리 수</li>
<li><strong>두 번째 띠</strong>: 10의 자리 수</li>
<li><strong>세 번째 띠</strong>: 1의 자리 수</li>
<li><strong>네 번째 띠</strong>: 10의 배수</li>
<li><strong>다섯 번째 띠</strong>: 허용 오차</li>
</ol>
</li>
<li>
<p>저항의 색상 코드</p>

색상 | 값
-- | --
검정색 | 0
갈색 | 1
빨간색 | 2
주황색 | 3
노란색 | 4
초록색 | 5
파란색 | 6
보라색 | 7
회색 | 8
흰색 | 9
금색 | ±5%
은색 | ±10%


</li>
</ul>
<h3>다이오드와 트랜지스터</h3>
<ul>
<li>
<p>다이오드 (Diode)</p>
<ul>
<li><strong>전자 기호</strong>: 다이오드는 전류의 흐름을 한 방향으로 제어하는 소자.</li>
<li><strong>기본 특성</strong>: 전류가 흐를 수 있는 방향을 정하며, 역전류를 방지하여 회로를 보호함.</li>
<li><strong>원리</strong>: 순방향 전압이 가해지면 낮은 저항을, 역방향 전압이 가해지면 높은 저항을 가짐.</li>
</ul>
</li>
<li>
<p>트랜지스터 (Transistor)</p>
<ul>
<li><strong>전자 기호</strong>: 전기 신호를 증폭하거나 스위칭하는 소자.</li>
<li><strong>기본 특성</strong>: NPN형, PNP형, MOSFET 등 다양한 종류가 있음.</li>
<li><strong>원리</strong>: 에미터(E), 베이스(B), 컬렉터(C) 세 개의 단자로 구성되며, 베이스에 흐르는 작은 전류에 의해 에미터와 컬렉터 사이에 큰 전류를 흐르게 함.</li>
</ul>
</li>
</ul>
<h1>라즈베리파이 DHT11 실습</h1>
<h2>과정</h2>
<ol>
<li>
<p><strong>라즈베리파이4 운영체제 업데이트 및 업그레이드</strong></p>
<p><code>Sudo apt-get update</code></p>
<p><code>sudo apt-get upgrade</code></p>
</li>
<li>
<p>python3 , pip 설치</p>
<p>python 버전 확인 후 버전 2거나 없으면 설치.</p>
<p><code>sudo apt-get install python3.8 python3-pip</code></p>
</li>
<li>
<p>DHT11 실습 파이썬 코드 라이브러리 설치</p>
<ol>
<li>
<p>라이브러리 설치</p>
<p><code>git clone https://github.com/adafruit/Adafruit_Python_DHT.git
</code></p>
</li>
<li>
<p>파이썬 패키지 설치</p>
<ul>
<li>
<p>라이브러리를 설치한 폴더로 이동.</p>
<p><code>cd Adafruit_Python_DHT</code></p>
</li>
<li>
<p>설치</p>
<p><code>sudo python setup.py install</code></p>
<p>안되면</p>
<p><code>sudo python setup.py install --force-pi</code></p>
</li>
<li>
<p>다시 홈 디렉토리로 이동</p>
<p><code>cd</code></p>
</li>
</ul>
</li>
<li>
<p>libgpiod 설치</p>
<p><code>sudo apt-get install –y libgpiod-dev</code></p>
</li>
<li>
<p>라이브러리 설치</p>
<p><code>sudo pip3 isntall adafruit-circuitpython-dht</code></p>
</li>
</ol>
</li>
<li>
<p>파일 생성 후 아래 코드 입력</p>
<pre><code class="language-python">import time
import board
import adafruit_dht
dhtDevice = adafruit_dht.DHT11(board.D4)
temperature_c = dhtDevice.temperature        
temperature_f = temperature_c * (9 / 5) + 32    
humidity = dhtDevice.humidity
print(&quot;Temp: {:.1f} F / {:.1f} C    Humidity: {}% &quot;.format(temperature_f, temperature_c, humidity))
time.sleep(2.0)
</code></pre>
<ul>
<li>
<p>라이브러리 import</p>
<pre><code class="language-python">import time
import board
import adafruit_dht
</code></pre>
</li>
<li>
<p>DHT11 센서 객체 생성</p>
<pre><code class="language-python">dhtDevice = adafruit_dht.DHT11(board.D4)
</code></pre>
<p>센서가 연결된 핀 (ex. D4)를 지정. D4를 통해 데이터를 읽어옴.</p>
</li>
<li>
<p><code>dhtDevice.temperature</code> 와 <code>dhtDevice.humidity</code> 를 사용해 온도, 습도 값 읽어오기.</p>
<pre><code class="language-python">temperature_c = dhtDevice.temperature
</code></pre>
</li>
<li>
<p>섭씨 온도를 화씨 온도로 변환</p>
<pre><code class="language-python">temperature_f = temperature_c * (9 / 5) + 32
</code></pre>
</li>
<li>
<p>출력</p>
<pre><code class="language-python">print(&quot;Temp: {:.1f} F / {:.1f} C    Humidity: {}% &quot;.format(temperature_f, temperature_c, humidity))
</code></pre>
</li>
<li>
<p>2초 동안 대기한 후 프로그램을 다시 실행할 수 있도록 시간을 설정</p>
<pre><code class="language-python">time.sleep(2.0)
</code></pre>
</li>
</ul>
</li>
<li>
<p>실행</p>
</li>
</ol>
<h2>실습 결과</h2>
<p><img src="https://github.com/user-attachments/assets/5f72c884-b005-4630-ad59-1d1607735ac0" width="500" /></p>

<h1>Node Red 설치 &amp; 기본 실습</h1>
<h2>Node Red 설치</h2>
<ol>
<li>
<p>라즈베리파이에 접속</p>
</li>
<li>
<p>패키지 관리자 APT의 패키지 목록 업데이트.</p>
<p>시스템이 설치할 수 있는 최신 패키지 정보로 목록 갱신.</p>
<p><code>sudo apt-get update</code></p>
</li>
<li>
<p>node js, node red 설치</p>
<p><code>sudo apt-get install nodejs</code></p>
<p><code>sudo npm install -g --unsafe-perm node-red</code></p>
</li>
<li>
<p>node red 실행 후 끄기</p>
<p><code>node-red</code></p>
</li>
<li>
<p>@iiot2k/node-red-gpio 패키지 설치</p>
<p>node red를 실행했다 끄면 node red 폴더가 생성되는데 그 안에 패키지를 설치한다.</p>
<p><code>cd ~/.node-red</code></p>
<p><code>npm install @iiot2k/node-red-gpio</code></p>
<p>아래 노드들을 사용할 수있게 됨.</p>
<p><img src="https://github.com/user-attachments/assets/53fab409-24ac-4f87-a625-53a67685604b" width="200" /></p>
</li>
</ol>
<h2>Node Red에서 기본 LED 실습</h2>
<ol>
<li>
<p>node-red 실행</p>
<p><code>node-red</code></p>
</li>
<li>
<p>서버 접속</p>
<p><img src="https://github.com/user-attachments/assets/53376a75-040d-4d54-9bc1-beb8bba0670e" width="500" /></p>
</li>
<li>
<p>플로우 작성</p>
<p>boolean 타입 true false ‘injection’ 두개 생성.</p>
<p>‘out-gpio’ 생성해 데이터 입력받을 GPIO 핀 입력하고 injection 과 연결.</p>
<p><img src="https://github.com/user-attachments/assets/075b9e95-d50b-4a47-8830-ce70830aaa0c" width="600" /></p>
<p><img src="https://github.com/user-attachments/assets/7fbfe273-83e7-4e5c-96ef-cb7340bb9cce" width="600" /></p>
</li>
<li>
<p>실행</p>
<p>‘Deploy’ 클릭.</p>
<p><a href="https://drive.google.com/file/d/1BBH1ZFsvQcZLW6_s5DDxkDwgwrfVTir1/view?usp=sharing">실습 영상</a></p>
</li>
</ol>
<!-- notionvc: 7a624636-f233-4220-b157-02be2bc8ce4c -->
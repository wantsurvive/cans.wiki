아래는 요청하신 내용을 다듬은 마크다운 형식의 문서입니다.


# Python으로 DHT11 실습 + Raspberry Pi Node-RED 설치 및 기본 실습


## DHT11 온습도 센서 실습

DHT11 온습도 센서를 사용하여 현재 온도와 습도를 측정하는 코드를 작성하였습니다. 아래는 Python 코드를 통해 DHT11 센서에서 데이터를 읽어오는 과정입니다.

### 코드

```python
import time
import board
import adafruit_dht

# DHT11 센서 초기화
dhtDevice = adafruit_dht.DHT11(board.D4)

# 온도 및 습도 측정
temperature_c = dhtDevice.temperature        
temperature_f = temperature_c * (9 / 5) + 32    
humidity = dhtDevice.humidity

# 결과 출력
print("Temp: {:.1f} F / {:.1f} C    Humidity: {}% ".format(temperature_f, temperature_c, humidity))
time.sleep(2.0)
```

위와 같은 방법으로 하였으나 에러코드가 발생하여 코드를 몇개 수정하여 아래 코드로 실행하였더니 정상적으로 실행 되었습니다.

### 코드
```python
import time
import board
import adafruit_dht

dhtDevice = adafruit_dht.DHT11(board.D4)

while True:
    try:
        # 온도 및 습도 읽기
        temperature_c = dhtDevice.temperature
        temperature_f = temperature_c * (9 / 5) + 32
        humidity = dhtDevice.humidity
        
        if humidity is not None and temperature_c is not None:
            print("Temp: {:.1f} F / {:.1f} C    Humidity: {}% ".format(temperature_f, temperature_c, humidity))
        else:
            print("Failed to retrieve data from sensor")

    except RuntimeError as error:
        # 센서 오류 처리
        print(error.args[0])
        
    except Exception as error:
        dhtDevice.exit()
        print("Error: ", error)

    time.sleep(2.0)
```

### 결과

<img width="50%" src="https://github.com/user-attachments/assets/780979d0-92cf-4537-b866-084ae6fdbd67"/>


<img width="30%" src="https://github.com/user-attachments/assets/557aee69-dc8b-4258-9607-d80801d56906"/>


##  Node-RED 설치 및 기본 기능 실습

Node-RED는 IoT 애플리케이션을 시각적으로 구성할 수 있는 도구입니다. 다음은 Node-RED를 설치하고 기본 기능을 실습하는 과정입니다.

### Node-RED 설치

1. **패키지 목록 업데이트**
   ```bash
   sudo apt-get update
   ```

2. **Node.js 설치**

   기본적으로 `apt-get install nodejs` 명령어를 사용하여 설치하지만, 오류가 발생할 경우 아래 방법으로 Node.js를 설치합니다.
   ```bash
   curl -fsSL https://deb.nodesource.com/setup_14.x | sudo -E bash -
   sudo apt-get install -y nodejs
   ```

3. **Node-RED 설치**
   ```bash
   sudo npm install -g --unsafe-perm node-red
   ```

4. **Node-RED 실행**
   ```bash
   node-red
   ```

5. **GPIO 노드 설치**
   ```bash
   cd ~/.node-red
   npm install @iiot2k/node-red-gpio
   ```

## 설치후 Node-red 페이지 접속

Node-RED의 설치 및 기본 설정 후 성공적으로 실행되었습니다. 기본 기능을 활용하여 플로우를 구성할 수 있었으며, 다양한 IoT 애플리케이션을 시각적으로 설정할 수 있는 환경이 구축되었습니다.
<img width="50%" src="https://github.com/user-attachments/assets/0339947c-89e8-46b0-88eb-c9ce638bf339"/>

## Node-RED 플로우 구현

Node-RED의 다양한 기능을 활용하여 플로우를 구현하였습니다. 구현 과정은 외부 자료를 참고하여 실습하였습니다.

> 참고 링크: [[Node-RED 시작하기](https://nodered.org/docs/getting-started/)](https://rasino.tistory.com/entry/%E3%80%90Node-RED-1%E3%80%91%EB%85%B8%EB%93%9C-%EB%A0%88%EB%93%9C%EC%9D%98-%EC%8B%9C%EC%9E%91-Start-of-Node-RED-%E2%91%A0)

### 실습 결과

https://github.com/user-attachments/assets/51f7ea67-1545-4f66-accf-8e7561e7eea3




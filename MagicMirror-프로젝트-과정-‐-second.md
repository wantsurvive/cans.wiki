# MagicMirror Google Assistant Integration Guide

## 1. 미세먼지 모듈 준비

### 1.1 도시 이름 검색
- [https://aqicn.org/search](https://aqicn.org/search) 에 방문하여 도시 이름 검색.
- URL에서 `city/` 뒤의 주소를 복사하여 저장.

---

## 2. 미세먼지 모듈 설치

### 2.1 MagicMirror에 모듈 추가
```bash
cd ~/MagicMirror/modules
git clone https://github.com/CFenner/MMM-AirQuality
cd MMM-AirQuality
npm install
cd ~
```

### 2.2 config.js 설정
```bash
geany MagicMirror/config/config.js
```
하단에서 세 번째 윗줄에 다음 내용을 추가:
```javascript
{
  module: 'MMM-AirQuality',
  position: 'top_right',
  config: {
    token: "your_token",
    location: "kr/gyeonggi/gunpo",
    lang: "kr"
  }
},
```

---

## 3. 오디오 장치 설정

### 3.1 스피커 설정
- `aplay -l` 명령어로 스피커의 카드 번호와 디바이스 번호 확인 (예: 카드 3, 디바이스 0).
- 3.5mm 스피커 사용 시 별도의 설정이 필요 없음.
- USB 스피커/사운드카드 사용 시:
  ```bash
  sudo raspi-config
  ```
  - **1 System Options > S2 Audio**에서 적절한 장치 선택.

### 3.2 마이크 설정
- `arecord -l` 명령어로 마이크의 카드 번호와 디바이스 번호 확인.
- `.asoundrc` 파일 생성 및 편집:
  ```bash
  sudo nano ~/.asoundrc
  ```
  USB 마이크 + 3.5mm 스피커의 경우:
  ```plaintext
  pcm.!default{
    type asym
    playback.pcm{
      type hw
      card 0
    }
    capture.pcm{
      type plug
      slave.pcm "hw:1,0"
    }
  }
  ctl.!default{
    type hw
    card 0
  }
  ```
  - `hw:1,0` 부분을 마이크의 카드 번호와 디바이스 번호로 수정 후 저장.

### 3.3 스피커 및 마이크 테스트 
- (마이크 사운드 카드가 없어서 마이크 테스트는 진행 불가하였음)
- 스피커 테스트:
  ```bash
  speaker-test -t wav
  ```
- 마이크 테스트:
  ```bash
  arecord --format=S16_LE --duration=5 --rate=16000 --file-type=raw test.raw
  aplay --format=S16_LE --rate=16000 test.raw
  ```
- 소리가 작거나 크다면 `alsamixer`로 조정.

---

## 4. Google Cloud Platform 설정

### 4.1 프로젝트 생성
1. [Google Actions Console](https://console.actions.google.com/) 에 접속.
2. 새 프로젝트 생성 후 이름 입력.

### 4.2 API 활성화
1. [Google Cloud Console](https://console.cloud.google.com/) 에 접속.
2. 좌측 메뉴에서 **API 및 서비스 > 라이브러리** 선택.
3. 다음 API를 검색하여 활성화:
   - Google Assistant API
   - Photos Library API
   - YouTube Data API v3

### 4.3 OAuth 인증 정보 생성
1. 좌측 메뉴에서 **API 및 서비스 > OAuth 동의화면** 선택.
2. **외부** 선택 후 이메일 및 개발자 정보를 입력.
3. 저장 후 **사용자 인증 정보**로 이동.
4. **OAuth 클라이언트 ID 생성**:
   - **Application type**: Web application
   - 승인된 리디렉션 URL: `https://googleassistant.bugsounet.fr` 추가.
5. JSON 파일 다운로드 후 저장.

---

## 5. MMM-GoogleAssistant 모듈 설치

### 5.1 모듈 설치
```bash
cd ~/MagicMirror/modules
git clone https://github.com/bugsounet/MMM-GoogleAssistant
cd MMM-GoogleAssistant
npm install
```

### 5.2 자격 증명 설정
1. 다운로드한 OAuth 2.0 인증 정보를 `MMM-GoogleAssistant` 폴더로 복사.
2. 파일 이름을 `credentials.json`으로 변경.
3. 토큰 생성:
   ```bash
   cd MagicMirror/modules/MMM-GoogleAssistant
   npm run token
   ```
4. 로그인 및 권한 허용 후 제공된 코드를 터미널에 붙여넣기.

### 5.3 config.js 설정
```bash
geany MagicMirror/config/config.js
```
다음 내용을 추가:
```javascript
{
  module: "MMM-GoogleAssistant",
  configDeepMerge: true,
  config: {
    assistantConfig: {
      lang: "ko-KR",
      latitude: 37.3460,
      longitude: 126.550
    }
  }
},
```

---

## 6. EXT-Detector 모듈 설치

### 6.1 설치 및 설정
```bash
cd ~/MagicMirror/modules
git clone https://github.com/bugsounet/EXT-Detector
cd EXT-Detector
npm install
```

### 6.2 config.js 설정
```bash
geany MagicMirror/config/config.js
```
다음 내용을 추가:
```javascript
{
  module: "EXT-Detector",
  position: "top_left",
  configDeepMerge: true
},
```

---

## 7. 날씨 정보 오류 해결
- OpenWeather API가 3.0 버전으로 업데이트되어 유료 버전만 지원.
- API 버전을 강제로 2.5로 설정하여 문제 해결.

```javascript
weatherProvider: "openweathermap",
apiVersion: "2.5",
```

![image](https://github.com/user-attachments/assets/475e4b55-6b59-4e99-82f4-ec98371d57f3)

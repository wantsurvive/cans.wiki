# 프로젝트 진행 과정 및 문제 해결 정리

### 1. 사운드 카드 문제와 해결 과정
- 초기 문제: 라즈베리파이가 기본 오디오 3.5mm 디바이스를 인식하지 못함.
  - 원인 추측: 초기 설치 시 디바이스가 변경되었기 때문으로 추정.
- 해결 방법: USB 타입 이어폰을 사용하여 진행.
  - 결과: 마이크와 스피커(이어폰 듣기 및 말하기)가 정상적으로 작동.

### 2. Google Assistant 모듈 재설치
- 기존 모듈 오작동: 디바이스 변경으로 인해 오류 발생.
- Google Assistant 모듈 재설치.

### 3. 설치 과정 (중복 내용 생략)
#### 오디오 장치 설정
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install --reinstall alsa-utils
```

#### Google Assistant 플랫폼 설정 및 모듈 설치
1. Google Assistant 플랫폼 설정.
2. Google Assistant 모듈 설치.

#### EXT-Detector 모듈 설치
- Porcupine 관련 오류 발생:
  ```
  [ERROR] [DETECTOR] [PORCUPINE] Error: No AccessKey provided in config!
  [ERROR] [DETECTOR] [PORCUPINE] Can't init Porcupine! (missing accessKey)
  ```

### 4. Porcupine AccessKey 문제 해결 시도
#### 첫 번째 방법: AccessKey 발급 및 코드 수정
```javascript
detector: {
    debug: false,
    models: [
        {
            file: "javis.ppn",
            sensitivity: "0.6",
        }
    ],
    porcupine: {
        accessKey: "발급받은_Your_Porcupine_AccessKey"
    }
}
```
#### 두 번째 방법: Porcupine 설정 제거
```javascript
detector: {
    debug: false,
    models: [], // 빈 배열로 설정
    porcupine: null // Porcupine 설정 제거
}
```
- 두 방법 모두 실패.
- 기능은 정상 작동하므로 현재 상태로 사용 결정.

### 5. Google Photos 모듈 추가
#### 설치 과정
1. 모듈 다운로드 및 설치:
   ```bash
   cd ~/MagicMirror/modules
   git clone https://github.com/bugsounet/EXT-GooglePhotos
   cd EXT-GooglePhotos
   npm install
   npm run token
   ```
2. Google Photos API 설정:
   - `Shift + Y`를 눌러 API 사용 설정.
   - 인터넷 창이 뜨면 로그인 후 코드를 복사하여 붙여넣기.

3. `config.js` 파일 수정 추가:
```javascript
{
    module: 'EXT-GooglePhotos',
    position: 'top_left',
    config: {
        debug: false,
        displayType: 0,
        displayDelay: 10 * 1000,   // 사진 갱신 시간 (ms 단위)
        displayInfos: false,       // 사진 정보를 표시할지 여부
        albums: ["앨범 이름"],
        sort: "random",          // 정렬 방식: "old", "new", "random"
        hiResolution: true,
        timeFormat: "DD/MM/YYYY HH:mm",
        moduleHeight: 300,
        moduleWidth: 300
    }
},

```

### 오류
- 기존에 잘 작동하던 모듈들이 구글 어시스턴트와 포토가 추가 되면서 자원값이 모자란 이유로 오류가 생김 리미트 시간을 늘리고 다른 대안을 사용하였는데도 구동이 안됨
- 이 오류는 해결이 물리적으로 밖에 안되는 것으로 예측하여 이번주에 교수님께 라즈베리파이5를 받아서 한번 실행해 볼 계획임


---

### 결과
- Google Assistant와 EXT-Detector 모듈은 기능상 정상 작동. 하지만 기존 모듈들이 작동하지 않는 오류가 생김
- Porcupine 관련 오류는 해결하지 못했지만 프로젝트 진행에는 무리가 없음.
- Google Photos 모듈 추가 성공.


![image](https://github.com/user-attachments/assets/3cb811ff-d693-404d-89b1-a39e2328470b)
![image](https://github.com/user-attachments/assets/45ac7bb1-3fd0-4cec-b834-75d98cadd367)
![image](https://github.com/user-attachments/assets/140a28ba-99de-4d2c-a65c-4f58c926fe96)

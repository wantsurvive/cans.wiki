# MagicMirror2 설치 및 설정 가이드

## 1. MagicMirror2 설치

1.1 터미널에서 Node.js 설치 스크립트 실행:
```bash
curl -sL https://deb.nodesource.com/setup_14.x | sudo -E bash -
```

1.2 Node.js 설치:
```bash
sudo apt install -y nodejs
```

만약 1.2가 실패할 경우:
```bash
sudo apt-get download nodejs
sudo dpkg --force-overwrite -i node<Tab>
```

1.3 MagicMirror 저장소 복제:
```bash
git clone https://github.com/MichMich/MagicMirror
```

1.4 MagicMirror 디렉토리로 이동:
```bash
cd MagicMirror/
```

1.5 의존성 설치:
```bash
npm install
```

1.6 설정 파일 복사:
```bash
cp config/config.js.sample config/config.js
```

1.7 MagicMirror 실행:
```bash
npm run start
```

## 2. 자동실행 설정

2.1 PM2 설치:
```bash
sudo npm install -g pm2
```

2.2 PM2 시작 스크립트 생성:
```bash
pm2 startup
```

2.3 출력된 명령어를 복사하여 실행

2.4 홈 디렉토리로 이동:
```bash
cd ~
```

2.5 실행 스크립트 생성:
```bash
sudo nano mm.sh
```

2.6 다음 내용 붙여넣기:
```bash
cd ~/MagicMirror
DISPLAY=:0 npm start
```
붙여넣고 Ctrl+X, Y, Enter로 저장 및 종료

2.7 스크립트에 실행 권한 부여:
```bash
sudo chmod +x mm.sh
```

2.8 PM2로 스크립트 실행:
```bash
pm2 start mm.sh
```

2.9 자동실행 설정:
- 자동실행 중지: `pm2 stop mm`
- 자동실행 재시작: `pm2 restart mm`

## 3. 한글 설정 & 날씨

1. https://openweathermap.org/ 에 가입
2. 로그인 후 계정 - My API Keys에서 API Key를 복사
3. 지역 loacation, ID 값 알아내기 - Gunpo / 1842030



4. 터미널에서 설정 파일 열기:
```bash
geany MagicMirror/config/config.js
```

5. [`config.js`](https://docs.google.com/document/d/1gQE9ALUlUjwr7B7DfX-0Zq7XB2BBFJ7VLSDTs5Q4pug/edit?tab=t.0) 내용을 복사하여 붙여넣기

6. `cd MagicMirror` 입력 후 `npm start`로 실행 확인

   - 이 부분이 오류로 로드 중 상태로 계속 표시됨 (아직 해결 못함, 도움 필요)

## 4. 구글 캘린더 연동

1. 크롬에서 Google 캘린더 열기
2. 왼쪽 '내 캘린더' 아래 캘린더 설정 열기
3. '비공개 주소' 복사
4. 라즈베리파이 터미널에서 설정 파일 열기:
```bash
geany MagicMirror/config/config.js
```
5. `calendar` 부분에서 `header`를 ‘김한규 님의 일정’으로 수정
6. `url`에 복사한 캘린더 주소 붙여넣기

## 5. 달력 추가

1. 모듈 디렉토리로 이동:
```bash
cd ~/MagicMirror/modules
```

2. 월간 달력 모듈 복제:
```bash
git clone https://github.com/PalatinCoder/MMM-MonthCalendar.git
```

3. 모듈 디렉토리로 이동:
```bash
cd MMM-MonthCalendar
```

4. 의존성 설치:
```bash
npm install
```

5. 홈 디렉토리로 이동:
```bash
cd ~
```

6. 설정 파일 열기:
```bash
geany MagicMirror/config/config.js
```

7. `calendar` 모듈 바로 위에 다음 내용 추가:
```javascript
{
    module: 'MMM-MonthCalendar',
    position: "top_left",
    header: "",
    config: {
        updateDelay: 60,
        showAdjacentMonths: true
    }
},
```

## 6. 뉴스 RSS 주소 만들기

1. [Google Alerts](https://www.google.co.kr/alerts)에 접속
2. 검색창에 원하는 검색어 입력 후 '옵션 더보기' 클릭
3. '수신 위치'를 'RSS 피드'로 설정
4. 생성된 RSS 피드 주소 복사
5. 터미널에서 설정 파일 열기:
```bash
geany MagicMirror/config/config.js
```
6. `newsfeed` 모듈의 `title`과 `url` 수정



# 첫번째 프로젝트 주차 결과
![image](https://github.com/user-attachments/assets/a28e07a8-ee5c-4d81-b18e-3a0b21450d53)







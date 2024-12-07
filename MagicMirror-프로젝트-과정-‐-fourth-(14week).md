
# MagicMirror에서 YouTube 모듈 설치 및 에러

## 진행 내용

### 1. 라즈베리파이 5 업그레이드
- **SSD 이전** 후 라즈베리파이 5에서 MagicMirror 실행.
- 대부분 모듈 정상 작동 확인.  
  (*간헐적으로 에러 발생*)



### 2. EXT-YouTube 모듈 설치 시도
1. **설치 명령어**
   ```bash
   cd ~/MagicMirror/modules/
   git clone https://github.com/bugsounet/EXT-YouTube
   cd EXT-YouTube
   npm install
   ```

2. **`config.js` 설정**
   ```javascript
   {
     module: "EXT-YouTube",
     position: "top_center",
     config: {
       fullscreen: false,
       width: "30vw",
       height: "30vh",
       useSearch: true,
       alwaysDisplayed: true,
       displayHeader: true,
       username: "???", // Support 포럼 ID
       password: "???", // 포럼에서 발급받은 비밀번호
     }
   },
   ```

3. **추가 설정**
   - `recipes`에 아래 코드 추가:
     ```javascript
     recipes: [
       "../../EXT-YouTube/recipe/EXT-YouTube.js",
     ],
     ```

---

### 3. 문제 분석 및 해결 시도
1. **문제 가정**
   - `EXT-Detecter` 또는 `EXT-GoogleAssistant` 모듈의 오류.
   - `username`과 `password` 설정 오류.

2. **해결 시도**
   - 관련 모듈 재설치 및 설정 수정 → **결과**: 여전히 작동 안 함.
   - 다양한 값으로 `username`과 `password` 대입 → **결과**: 실패.

---

### 4. EXT-Browser 모듈 대안 설치
1. **설치 명령어**
   ```bash
   cd ~/MagicMirror/modules
   git clone https://github.com/bugsounet/EXT-Browser
   cd EXT-Browser
   npm install
   ```

2. **`config.js` 설정**
   ```javascript
   {
     module: "EXT-Browser",
     config: {
       debug: false,
       displayDelay: 60 * 1000,
       scrollActivate: false,
       scrollStep: 25,
       scrollInterval: 1000,
       scrollStart: 5000
     }
   },
   ```

---

## 결론
- **EXT-YouTube 모듈 작동 실패.**
  - 결과: 유튜브 모델을 제외한 모델들은 정상 작동.
- **EXT-Browser 모듈 대체 설치로 기능 추가.**

---
프로젝트 마무리 화면

![image](https://github.com/user-attachments/assets/34e47c86-3925-4d5f-96f6-69e7d186e20c)
![image](https://github.com/user-attachments/assets/5c498544-22f3-4ae7-b631-10bcda1f2e3e)
![image](https://github.com/user-attachments/assets/603781bc-dda0-42ed-b48c-137a2d62136a)
![image](https://github.com/user-attachments/assets/b4c8e6e6-7ad9-4604-8487-7ea6435f1e5f)










https://github.com/user-attachments/assets/c72bc4eb-e91c-405e-b69b-c96d431d65dd



https://github.com/user-attachments/assets/384c6fcd-bad6-4816-b4e4-c977c076f67e












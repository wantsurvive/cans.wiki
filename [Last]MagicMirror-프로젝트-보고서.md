# MagicMirror 프로젝트 보고서

## 1. 프로젝트 개요
<img width="40%" src="https://github.com/user-attachments/assets/ff4cd6cc-3562-4b29-b268-6a05d5d6a3a4"/>



### 1.1 프로젝트 배경
스마트 미러(Smart Mirror)는 일상생활에서 필요한 정보(날씨, 시간, 일정 등)를 직관적으로 제공하며, 사용자 경험을 혁신적으로 개선할 수 있는 IoT 기술의 응용 사례입니다. 본 프로젝트는 라즈베리파이를 활용하여 MagicMirror 플랫폼을 구축하고, 다양한 모듈을 연동하여 사용자 맞춤형 스마트 미러를 구현하는 것을 목표로 합니다.

### 1.2 프로젝트 목적
- 라즈베리파이의 활용과 MagicMirror 플랫폼 설치를 통해 IoT 기술 이해 및 활용 능력 향상.
- 다양한 오픈소스 모듈 및 추가 기능 구현을 통해 사용자 경험을 극대화.

---

## 2. 프로젝트 준비 및 환경 구성

### 2.1 필요 장비
- **라즈베리파이** (OS: Raspberry Pi OS)
- 인터넷 연결 (노트북 핫스팟 이용)
- 전원 어댑터 및 케이블
- 사운드 카드 및 스피커, 마이크

### 2.2 소프트웨어 구성
- **MagicMirror**: Node.js 기반 스마트 미러 오픈소스 플랫폼.
- **Node.js 및 npm**: MagicMirror 실행 필수 구성 요소.
- **모듈 설치**: 다양한 사용자 맞춤형 기능 구현.

---

## 3. 프로젝트 단계

### 3.1 MagicMirror 플랫폼 설치
1. **라즈베리파이 OS 설치 및 초기 설정**
   - Raspberry Pi Imager를 이용해 OS 설치.
   - SSH 및 VNC 활성화.
2. **Node.js 및 npm 설치**
   - MagicMirror 호환 버전 확인 후 설치.
3. **MagicMirror 클론 및 설치**
   - GitHub에서 MagicMirror 소스 클론.
   - `npm install` 명령어로 필수 의존성 설치.

### 3.2 기본 및 응용 모듈 구성
- **시간 및 날짜 모듈**
- **날씨 모듈** (OpenWeather API 연동)
- **구글 캘린더 및 일정 모듈) (Google calendar API 연동)
- **뉴스 모듈** (RSS 피드 활용)
- **미세먼지 모듈** (Air Quality open API 연동)
- **구글 어시스턴트 모듈** (Google Assistant Porcupine AccessKey 활용)
- **구글 포토 모듈** (Google Photos API 연동)
- **Youtube 모듈** (토큰값 인증 불가로 작동X)
- **브라우저 모듈** (Google Assistant 부가적인 추가 기능 모듈)


### 3.3 최적화 및 테스트
- 화면 해상도와 UI 구성 최적화.
- 모듈 간 충돌 테스트 및 디버깅.

---

## 4. 결과물 및 활용 방안

### 4.1 최종 구현 결과

- default 화면

<img width="50%" src="https://github.com/user-attachments/assets/a00e038b-b640-41cd-ac8e-ebe38a1dd3e2"/>
<img width="50%" src="https://github.com/user-attachments/assets/34e47c86-3925-4d5f-96f6-69e7d186e20c"/>

----

- 구글 어시스턴트에 정보 검색을 요청 하였을때 

<img width="50%" src="https://github.com/user-attachments/assets/5c498544-22f3-4ae7-b631-10bcda1f2e3e"/>

https://github.com/user-attachments/assets/c72bc4eb-e91c-405e-b69b-c96d431d65dd


---

- 어시스턴트에 일상적인 이야기를 요청하였을때

<img width="50%" src="https://github.com/user-attachments/assets/603781bc-dda0-42ed-b48c-137a2d62136a"/>
<img width="50%" src="https://github.com/user-attachments/assets/b4c8e6e6-7ad9-4604-8487-7ea6435f1e5f"/>

https://github.com/user-attachments/assets/384c6fcd-bad6-4816-b4e4-c977c076f67e



- 사용자 친화적 인터페이스와 실시간 정보 제공.
- 음성 인식 및 대화형 기능 구현.


### 4.2 활용 방안
- 가정용 스마트 미러로 사용.
- IoT 기술 학습 및 연구 자료로 활용.
- 추가 모듈 개발 및 공유를 통한 확장성 강화.

---

## 5. 결론

본 프로젝트를 통해 라즈베리파이 5와 MagicMirror 플랫폼을 활용한 스마트 미러 제작 과정을 경험하였으며, IoT 기술의 가능성을 직접 체감할 수 있었습니다. 또한, 오픈소스 생태계와 하드웨어/소프트웨어 통합 작업의 중요성을 학습하는 계기가 되었습니다. 향후에는 AI와 더 밀접히 연계된 기능을 추가하여 사용자 경험을 더욱 발전시킬 계획입니다.

---




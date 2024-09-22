# Raspberry Pi OS 설치 및 실습 환경 구축 가이드
<img width="50%" src="https://github.com/user-attachments/assets/de576e45-c7c4-44c1-853d-20a6fcc791bf"/>

- 이 문서는 Raspberry Pi에 OS 설치, VNC 설정, 파이썬 가상환경 구축을 위한 단계별 가이드를 제공합니다.

## 준비물
- Raspberry Pi
- SD 카드 
- SD 카드 리더기
- Raspberry Pi 어댑터
- 노트북
---

## 1. Raspberry Pi OS 설치

### 1.1. SD 카드 준비
1. **SD 카드**를 리더기에 넣고 **컴퓨터에 연결**합니다.
2. [라즈베리 파이 공식 사이트](https://www.raspberrypi.com/software/)에 접속하여 **Raspberry Pi Imager**를 다운로드합니다.
3. **Raspberry Pi Imager** 프로그램을 열고 아래 단계를 따릅니다:
    - **Raspberry Pi 5** 선택
    - **Raspberry Pi OS 64-bit** 버전 선택
    - **SD 카드** 저장소 선택
    - **설정을 편집하기** 클릭 후 다음 항목 설정:
        - 사용자 이름, 비밀번호 설정
        - 무선 LAN (SSID, 비밀번호 입력)
        - **SSH 사용** 및 **비밀번호 인증 사용** 체크

---

## 2. VNC 설치 및 설정

### 2.1. 네트워크 설정
1. **노트북 핫스팟**을 켜고, **네트워크 이름(SSID)** 및 **비밀번호**를 2.4GHz 대역에서 설정합니다.
2. Raspberry Pi가 해당 네트워크에 연결되었는지 확인합니다.

### 2.2. Putty 및 VNC 설치
1. [Putty](https://www.putty.org/)를 설치합니다.
    - **Windows용 64-bit 버전** 선택
2. [VNC Viewer](https://www.realvnc.com/en/connect/download/viewer/)를 설치합니다.
3. Putty를 열고, Raspberry Pi의 IP 주소를 입력하여 접속합니다.

---

## 3. 파이썬 가상환경 설치

### 3.1. 터미널 설정
1. **Putty**에서 **IP 주소**를 그대로 넣고 **Open**을 클릭합니다.
2. **ID/PW**를 입력한 후 터미널로 접속합니다.
3. 터미널에서 다음 명령어로 Raspberry Pi 설정 메뉴에 접근합니다:
    ```bash
    sudo raspi-config
    ```
4. 아래 설정을 진행합니다:
    - **6 Advanced Options** → **6 Wayland** → **X11** → **OK** (기존 화면 전송 방식 사용)
    - **Tab 키** → **Finish** (재부팅)

### 3.2. VNC 설정
1. 재부팅 후 다시 터미널에 접속하여 설정을 계속 진행합니다:
    - **3 Interface Options** → **I2 VNC** → **Yes**
    - **2 Display Options** → **VNC Resolution** → **1600x1200** 설정 → **Finish**

2. **VNC Viewer**에서 새 연결을 생성합니다:
    - **VNC Server**에 Raspberry Pi의 IP 주소 입력
    - 이름은 자유롭게 설정

3. 생성한 아이콘을 더블클릭하여 **ID/PW**를 입력하고 접속합니다.

---

## 4. 파이썬 가상환경 구축

### 4.1. 프로젝트 폴더 생성
1. **VNC**에서 **파일 탐색기**를 열고 **my projects**라는 폴더를 만듭니다.
2. **my projects** 폴더 안에 **env** 폴더를 생성합니다.

### 4.2. 가상환경 설치
1. **my projects** 폴더에서 터미널을 열고, 다음 명령어로 파이썬 가상환경을 설정합니다:
    ```bash
    python -m venv --system-site-packages env
    ```

2. **Thonny**를 실행하여 파이썬 가상환경을 사용하도록 설정합니다:
    - 좌측 상단에서 **Programming** → **Thonny** 실행
    - 우측 하단을 클릭하여 **Configure Interpreter** 선택
    - **Python Executable** 경로를 `Home/my projects/env/bin/python3`로 설정
    - **Regular Mode**로 설정 후 재부팅



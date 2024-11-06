# Raspberry Pi와 Motion을 이용한 카메라 스트리밍 설정

 **Raspberry Pi**에서 **Motion**을 사용하여 USB 카메라의 스트리밍을 설정하고, 이를 **Node-RED 대시보드**에 표시하는 방법을 설명합니다.

## 준비 사항
- Raspberry Pi (Raspberry Pi OS 설치)
- USB 카메라
- Motion 소프트웨어 (mjpg-streamer, VLC 미디어 플레이어 등 다른 소프트웨어들도 많지만 모션이 대체적으로 사용량이 많습니다.TMI: 사실 설치 하였을 때 오류가 없는 유일한 소프트웨어 였습니다.)
- Node-RED 설치 및 설정

## 1. Motion 설치 및 설정

### 1.1 Motion 설치
먼저, Motion 소프트웨어를 설치하여 Raspberry Pi에서 카메라 스트리밍을 사용할 수 있도록 합니다.

```
sudo apt update
sudo apt install motion
```

### 1.2 Motion 설정 파일 수정
설치 후 설정 파일을 수정하여 네트워크를 통해 스트림을 볼 수 있도록 설정합니다.

```
sudo nano /etc/motion/motion.conf
```

설정 파일에서 다음 주요 항목을 수정합니다: 
항목들이 많기에 스트림 안에서 `ctrl + w`키를 활용하여 항목을 찾습니다.

- `daemon on`: 백그라운드에서 실행할 수 있도록 설정합니다.
- `stream_localhost off`: 네트워크를 통해 다른 장치에서도 스트림을 확인할 수 있도록 설정합니다.
- `stream_port 8081`: 스트림 포트를 지정합니다. (필요 시 원하는 포트 번호로 수정 가능)

설정 파일을 저장하고 종료합니다.

### 1.3 Motion 실행
Motion을 실행하여 카메라 스트림을 시작합니다.

```
sudo motion
```

이제 Raspberry Pi의 IP 주소와 설정한 포트(`8081`)를 통해 스트림에 접근할 수 있습니다. 예를 들어, ** "http://192.168.1.10:8081" **과 같은 형식으로 접근합니다.
접근하여 카메라가 잘 작동하는지 확인합니다.

## 2. Node-RED 대시보드에 스트림 표시

Raspberry Pi에서 Motion 스트림이 활성화되었으면, Node-RED 대시보드에 이를 표시할 수 있습니다.

### 2.1 Node-RED `ui_template` 노드 추가
Node-RED 편집 화면에서 `ui_template` 노드를 찾은 후 대시보드가 포함된 흐름에 추가합니다.

### 2.2 `ui_template` 노드 설정
- `ui_template` 노드를 더블 클릭하여 설정 창을 엽니다.
- 다음 HTML 코드를 `Template` 항목에 입력합니다:
<img width="50%" src="https://github.com/user-attachments/assets/705c8a83-441d-4a6b-80d7-a6928ca75a4b"/>

```html
<img src="http://<Raspberry_Pi_IP>:8081" width="100%" height="auto" />
```


  > **Note**: `<Raspberry_Pi_IP>` 부분을 Raspberry Pi의 실제 IP 주소로 대체하세요. 예를 들어, Pi의 IP 주소가 `192.168.1.10`이면 `http://192.168.1.10:8081`로 입력합니다.

### 2.3 대시보드 그룹 선택
`Group` 항목에서 스트림을 표시할 그룹을 선택하거나 새 그룹을 만듭니다. 그룹을 사용하면 여러 위젯을 논리적으로 분리하여 대시보드를 구성할 수 있습니다.
저는 따로 'camera' 그룹을 새로 생성하여 넣었습니다.

### 2.4 배포 및 확인
설정을 완료한 후 `Deploy` 버튼을 눌러 설정을 저장합니다. Node-RED 대시보드에 접속하여 실시간 스트림이 표시되는지 확인합니다.

## 3. 차트 추가
대쉬보드탭노드 중 차트 노드를 DH11에 붙여서 사용 합니다.
그룹은 온도로 분류 합니다.
<img width="50%" src="https://github.com/user-attachments/assets/1d543d1e-6fef-4175-b1f1-89292e8a9f61"/>

## 4. 결과 확인
<img width="50%" src="https://github.com/user-attachments/assets/035f7733-4249-4306-9c77-bdab16ab0cfc"/>

- 아래는 차트 추가후 결과(처음 실습할 때 차트를 빼 먹었음)

<img width="50%" src="https://github.com/user-attachments/assets/390888a4-dae8-4fb6-ab6d-b38f45e0d057"/>

- 이제 Node-RED 대시보드에서 실시간으로 USB 카메라 스트림을 확인할 수 있습니다. 
- Motion 소프트웨어는 간단한 보안 카메라 용도로도 유용하게 사용할 수 있으며, 추가 설정을 통해 영상 감지 기능 등도 활성화할 수 있습니다.

## 5. 추가 정보
- **Motion 설정 파일**에서 다양한 옵션을 통해 스트림 품질, 감지 설정 등을 조정할 수 있습니다.
- Node-RED 대시보드에서 다양한 `ui` 노드를 추가해 대시보드를 확장할 수 있습니다.



pip install opencv-python

pip install djitellopy

pip install opencv-python

## 1. Robomaster Tello Talent

- **교육용 드론**
    - 전문 촬영/레이싱용이라기보다 **수업 실습용**으로 안전하고 간단하게 만든 드론
- **작고 튼튼함 + 프로펠러 가드 있음**
    - 실내에서 돌리다 벽/사람에 닿을 수 있으니 안전장치(가드)를 기본으로 달아놓은 것
- **카메라: 5MP 사진 + 720p 영상 스트리밍**
    - 사진은 5MP 해상도로 찍고
    - 영상은 720p로 실시간 전송 가능하단 뜻
    - 전자식 흔들림 보정(EIS)이 있어서 손떨림 같은 걸 소프트웨어로 좀 줄여줌
- **비행 성능**
    - 배터리 1개로 오래 띄우면 **최대 비행시간 13분** (실제는 환경/조작에 따라 더 짧아질 수 있음)
    - 와이파이 연결 기준, 이상적인 환경에서 **최대 조종거리 100m 가능**
- **초보자용 모드가 많음**
    - 8D 플립(회전 묘기), Bounce, EZ Shots 같은 원터치 재미 기능을 넣어둠
- **안정 비행**
    - DJI 비행 제어 알고리즘으로 자세를 자동으로 잘 잡아줌
    - 초보가 조작해도 갑자기 뒤집히거나 훅 떨어질 확률이 상대적으로 낮아짐

## 2. **Adv. Programming & Customization**

- **오픈소스 프로그래밍으로 창의성을 열어라**
    - 앱으로만 날리는 게 아니라 **코드로 제어**할 수 있음
- **내장 ESP32 모듈**
    - ESP32는 많이 쓰는 마이크로컨트롤러/와이파이 모듈 계열
    - 드론에 확장 보드(컨트롤러)가 붙어서 코딩/확장 가능함
- **지원 언어/방식 다양함**
    - **스크래치(블록코딩)**: 완전 입문자용
    - **Python / Arduino / MicroPython**: 텍스트 코딩으로 확장
    - 즉, 수준별로 같은 드론을 가지고 단계 올라가게 설계됨
- **8x8 LED 도트 매트릭스**
    - 드론에 작은 전광판 같은 게 있어서 **글자/애니메이션/스크롤 텍스트** 표시 가능
    - 예: “HELLO” 띄우기, 화살표 표시, 표정 만들기 등
- **풀컬러 LED 인디케이터**
    - 상태등 색을 코드로 바꿀 수 있음
    - 예: 배터리 낮으면 빨강, 연결되면 초록, 특정 이벤트에서 파랑 점멸 같은 식으로 피드백 줄 수 있음
- **14핀 확장 인터페이스**
    - 외부 센서/부품을 붙일 수 있는 포트
    - I2C/UART/SPI/GPIO/PWM 같은 건 전자/임베디드에서 흔히 쓰는 통신/신호 방식
    - ⇒ 드론 + 센서 붙여서 프로젝트 확장 가능

## 3. Applications & Swarm Technology

- **AI/로봇/프로그래밍 교육에 적합**
    - 손으로 만지고 바로 결과가 보이니까 재미+이해
    - 코딩 결과가 드론 움직임으로 바로 보여서 직관적임
- **ToF 적외선 센서 내장**
    - ToF(Time of Flight): 적외선을 쏴서 돌아오는 시간으로 거리 재는 방식
    - **장애물 회피/거리 측정** 가능하고, **최대 1.2m**까지 정확하게 잴 수 있음
    - 즉, 벽 가까우면 멈추게 한다거나, 일정 거리 유지 비행 같은 게 가능해짐
- **멀티드론 스웜 제어**
    - 드론 여러 대를 동시에 제어해서 동기화된 비행(편대/대형)을 만들 수 있음
    - 교육용으로 여러 대 협업 알고리즘/제어를 보여주기 좋음
- **듀얼밴드 Wi-Fi(2.4/5.8GHz)**
    - 교실처럼 와이파이 기기 많으면 간섭 심해지는데
    - 주파수 선택 폭이 넓으면 **연결 안정성이 올라감**
    - 실습에서 끊기면 스트레스라 이게 중요한 포인트임

---

# Tello 드론 영상 스트리밍 및 녹화 실습 보고서

## 1. 실습 목적

본 실습의 목적은 DJI Tello 드론을 파이썬 스크립트로 제어하고, 드론 카메라 영상 스트림을 OpenCV로 실시간 표시하며 동시에 파일로 저장(녹화)하는 과정을 구현하는 것임. 이를 통해 드론 기반 컴퓨터 비전 실습의 기본 파이프라인(연결 → 스트림 수신 → 프레임 처리 → 저장)을 이해하고, 실제 프로젝트에서 사용할 수 있는 기본 코드 구조를 확보함.

## 2. 실습 환경

- OS: Windows 10/11
- Python 실행 환경: Anaconda(Conda) 가상환경
- 가상환경 이름: `UAV`
- Python 버전: 3.9.x (또는 실습에서 설정한 버전)
- 사용 라이브러리
    - `djitellopy`: Tello 드론 제어 및 스트림 수신
    - `opencv-python (cv2)`: 영상 표시 및 영상 파일 저장(VideoWriter)
    

## 3. 사전 준비

### 3.1 가상환경 활성화

PowerShell 또는 Anaconda Prompt에서 다음 명령으로 가상환경을 활성화했음.

```powershell
conda activate UAV
```

### 3.2 라이브러리 설치

```powershell
pip install djitellopy
pip install opencv-python
```

### 3.3 드론 네트워크 연결

Tello는 드론이 자체적으로 Wi-Fi(SSID: `TELLO-FE6645`)를 생성하며, 노트북이 해당 Wi-Fi에 연결되어야 파이썬 스크립트가 드론에 명령을 전달할 수 있음.

따라서 드론 전원을 켠 뒤, 노트북 Wi-Fi를 `TELLO-FE6645`로 연결했음. (인터넷 없음으로 표시되는 것은 정상)

## 4. 실습 방법

### 4.1 전체 흐름

1. Tello 객체 생성 및 연결(`connect`)
2. 비디오 스트림 활성화(`streamon`)
3. 프레임 읽기(`get_frame_read().frame`)
4. OpenCV로 화면 표시(`imshow`)
5. OpenCV VideoWriter로 파일 저장(`write`)
6. 종료 시 자원 정리(파일 저장 확정, streamoff, 창 닫기)

## 5. 구현 코드 및 설명

본 실습에서는 녹화 기능을 위해 OpenCV `VideoWriter`를 사용했다. 또한 스트림 초기 프레임이 늦게 들어오는 경우가 있어, 약 1.5초 워밍업을 추가하고, 프레임 및 VideoWriter 상태를 확인하는 진단 출력도 포함했음

### 5.1 녹화 코드 (tello_record.py)

```python
import cv2
import time
from djitellopyimport Tello

tello = Tello()
tello.connect()
tello.streamon()

frame_read = tello.get_frame_read()
time.sleep(1.5)# 스트림 워밍업

frame = frame_read.frame
if frameisNone:
print("❌ frame is None (video stream not coming in)")
    tello.streamoff()
raise SystemExit

height, width, _ = frame.shape
print("Frame size:", width, height)

video_writer = cv2.VideoWriter(
"tello_flight.mp4",
    cv2.VideoWriter_fourcc(*"mp4v"),
30,
    (width, height)
)

print("VideoWriter opened?", video_writer.isOpened())
ifnot video_writer.isOpened():
print("❌ VideoWriter failed to open (codec issue)")
    tello.streamoff()
raise SystemExit

print("Recording... Press 'q' to stop.")

try:
whileTrue:
        frame = frame_read.frame
if frameisNone:
continue

        video_writer.write(frame)
        cv2.imshow("Recording", frame)

if cv2.waitKey(1) &0xFF ==ord('q'):
break
finally:
    video_writer.release()
    tello.streamoff()
    cv2.destroyAllWindows()
```

### 5.2 코드 핵심 포인트

- `tello.streamon()` : 드론 카메라 스트림 시작
- `get_frame_read().frame` : 현재 프레임(BGR 이미지) 획득
- `cv2.VideoWriter(...)` : 영상 저장기 생성(파일명/코덱/FPS/해상도 필요)
- `video_writer.write(frame)` : 매 프레임을 파일에 기록
- `release()` : 저장 파일을 정상적으로 마무리(이거 안 하면 파일이 깨지거나 저장이 안 될 수 있음)

## 6. 실행 및 결과

- 실행 명령:

```powershell
python tello_record.py
```

- 실행 결과:
    - OpenCV 창에 드론 카메라 영상이 실시간 표시됨
    - `q` 키를 누르면 녹화 종료 및 저장 완료
    - 출력 파일 `tello_flight.mp4` 생성됨
    

### 6.1 저장 위치

코드에서 `"tello_flight.mp4"`는 상대경로이므로, **스크립트를 실행한 터미널의 현재 폴더**에 파일이 저장된다. 저장 위치 확인을 위해 다음 명령으로 현재 경로를 확인했다.

```powershell
pwd
dir tello_flight.mp4
```

## 7. 문제 발생 및 해결 과정

### 7.1 프레임이 None으로 들어오는 문제

- 증상: 스트림을 켰는데 프레임이 `None`으로 들어와 화면/저장이 되지 않음
- 원인: `streamon()` 직후 스트림 초기화가 완료되기 전일 수 있음
- 해결: `time.sleep(1.5)` 워밍업 시간을 추가하여 스트림 안정화 후 첫 프레임을 사용하도록 개선

### 7.2 영상 파일이 저장되지 않거나 0KB로 생성되는 문제(가능 이슈)

- 원인 후보: 코덱(mp4v) 또는 VideoWriter 초기화 실패
- 해결 방법: `video_writer.isOpened()`로 상태 확인 후, 실패 시 `.avi + XVID/MJPG` 등으로 변경하여 대응 가능
    
    (본 실습에서는 mp4v가 정상 동작하여 mp4 저장 성공)
    

## 8. 결론

본 실습을 통해 파이썬 환경에서 Tello 드론의 카메라 스트림을 수신하고, OpenCV로 실시간 시각화 및 파일 녹화까지 수행하는 기본 시스템을 구축했음. 이 파이프라인은 이후의 컴퓨터 비전 응용(객체 탐지, 추적, QR 인식 등)에서 동일하게 활용될 수 있으며, 프레임 처리(리사이즈/필터링/인식 결과 오버레이)와 결합하여 확장 가능함.
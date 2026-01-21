## 1. Data Engineering

- 데이터 엔지니어링 = **원시 데이터를 모아서 처리/변환해 분석과 의사결정에 쓸 수 있는 “구조화된 형태”로 만드는 과정**

1. **Requirements(요구사항)**
    - 문제 정의(Problem definition)
    - 권한/저작권/사용권(Permissions & rights)
    - 기계/사람이 모두 쓸 수 있는 포맷(Machine & human usable format)
    
2. **Gathering(수집)**
    - 데이터 소스(Data sources)
    - 사람(People)
    - 수집(Collection)
    - 라벨링(Labeling)

1. **Refinement(정제)**
    - 처리(Processing)
    - 검증(Validation)
    - 증강(Augmentation)
    
2. **Sustainment(운영/유지)**
    - 저장(Storage)
    - 보안(Security)
    - 에러(Errors)
    - 버전관리(Versioning)
    
- 데이터 사이언스/ML에서 “모델”만 중요한 게 아니라, **데이터가 안정적으로 들어오고(수집), 깨끗해지고(정제), 계속 관리되는(운영)** 게 실전에서는 더 중요함.
- 특히 **권한/동의(privacy, consent)**, **버전관리**, **에러 대응**이 빠지면 서비스 운영이 바로 무너짐.

## 2. Data Collection (Raw Data 수집)

- **데이터 출처(Sources of Data)** 예시:
    - 센서(Sensors): IoT, IMU, 환경, 의료, 산업 등
    - 로그(Logs): 시스템/앱/클릭스트림/텔레메트리
    - API: 금융/날씨/소셜 등
    - DB: SQL/NoSQL export
    - 사용자 생성 데이터: 이미지, 텍스트, 라벨, 크라우드소싱
    - 공개 데이터셋: UCI, Kaggle, OpenML
    
- **수집 방법(Collection Methods)**
    - 배치(Batch): CSV/JSON 덤프
    - 스트리밍(Streaming): Kafka, MQTT, RabbitMQ
    - 엣지/임베디드(Edge/Embedded): TinyML 기기, 모바일 앱
    
- **도전 과제(Challenges)**
    - 라벨링/어노테이션(수동, 반자동, 액티브 러닝)
    - 프라이버시/윤리(동의, 익명화)
    - 품질(결측, 노이즈, 중복, 편향)
    
- **배치 vs 스트리밍**
    - 배치: “한 번에 묶어서 파일로” (예: 하루치 로그 CSV)
    - 스트리밍: “데이터가 생기는 즉시 계속” (예: 센서 10Hz로 계속 전송)
    
- 실전에서는 **라벨링이 병목**이 되는 경우가 많고, IMU/오디오/영상 같은 센서 데이터는 **노이즈/결측/드리프트**가 기본으로 깔려 있어서 전처리 중요도가 커짐.

## 3. Data Collection Pipeline (MQTT)

- **MQTT로 실시간 데이터 수집 (Pub/Sub 모델)**
- Polling(물어보기)이 아니라 **Push(보내기)**
    
    → 기기가 데이터가 있을 때만 보내고, 서버는 즉시 받음.
    
    → 데이터 소스(센서)와 소비자(저장/분석 시스템)를 분리(Decouple)함.
    

- **파이프라인 흐름**
    1. **Collection (Publishers)**
        - 센서가 깨어나서 측정(온도/습도 등)
        - 특정 **Topic**으로 payload 발행(publish)
            
            예: `factory/machine_01/temp`
            
    2. **Transmission (Broker)**
        - MQTT 브로커(예: Mosquitto)가 메시지 수신
        - 해당 토픽을 구독(subscribe)한 곳으로 라우팅
    3. **Processing (Subscribers)**
        - DB/대시보드/AI모델이 토픽 구독
        - 즉시 받아서 저장/실시간 분석
        
- 왜 MQTT가 센서에 잘 맞나)
    - 센서는 보통 **저전력/불안정 네트워크** 환경이라,
        - 필요할 때만 보내는 **가벼운 프로토콜**이 유리함.
    - “브로커”가 가운데 있어서,
        - 센서가 DB를 직접 알 필요 없음
        - 구독자(소비자)를 여러 개 붙여도 센서 코드를 안 바꿔도 됨
            
            (대시보드 추가, 알람 시스템 추가 등)
            

## 4. M5Core2 → 로컬 RPI

<img width="1140" height="534" alt="image" src="https://github.com/user-attachments/assets/225d267e-f6f5-40fa-8e73-05ae399e6ce2" />

- 왼쪽 **M5Core2(센서 장치)** 가 온도/습도 같은 Sensor Data를 만들고
- → Wi-Fi로 보내서
- → 오른쪽 **Raspberry Pi Zero W2**에서 **Mosquitto MQTT Server**가 토픽을 구독하고 수신 (예: `sensor/data`)

- 데이터 흐름으로 읽는 법
    - M5Core2 = **Publisher**
    - RPI = **Broker(서버) + Subscriber(수신/처리) 역할도 가능**
    - 같은 토픽(`sensor/data`)에 대해
        - RPI가 “구독”하고 있으면 센서가 publish한 값을 받음
    - 이 구조가 실습에서 많이 쓰는 이유:
        - 라즈베리파이는 저장/처리(Python)까지 붙이기 쉬워서 “현장 게이트웨이”로 딱 좋음.
        

## 5. Data pre-processing (왜 전처리에 시간이 많이 드나)

- 데이터 사이언티스트는 **50% 이상을 전처리에 쓴다**
- 데이터 수집이 **두 번째로 시간이 많이 든다**
- 알고리즘 튜닝은 **비중이 작다**

- 이유
    - 모델 성능은 “알고리즘”보다도
        - 결측/이상치 처리,
        - 센서 캘리브레이션,
        - 라벨 품질,
        - 데이터 누수/편향 제거
            
            같은 것에서 크게 갈림.
            
    - **⇒ 좋은 데이터 파이프라인**이 성능의 절반 이상을 결정함.

## 6. Why data pre-processing? (전처리 필요한 이유)

- 전처리가 필요한 대표 문제들:
    - Incomplete: 속성이 빠지거나 결측 존재
    - Noisy: 이상치/오류값 포함
    - Inconsistent: 서로 충돌/불일치
    - Missing values: NULL/빈칸
    - Invalid values: 예) 성별 값이 엉뚱함
    - Uniqueness: 동일 ID가 반복(중복)
    - Misspellings: 철자 오류

- 센서/로그에서 자주 터지는 케이스)
    - IMU/센서: 스파이크(순간 튐), 드리프트(서서히 치우침), 샘플 누락
    - 로그: 중복 이벤트, 타임스탬프 뒤죽박죽, 스키마 변경으로 필드 누락
    - 이런 문제를 안 잡으면 모델이 “패턴”이 아니라 **오류를 학습**해버림.

## 7. Data Pre-Processing (기법들 정리)

- **Missing Values(결측치)**
    - 제거 or 대체(평균/중앙값/보간/모델 기반)
    - 센서에서는 보간(interpolation)이 자주 쓰임
    
- **Outliers(이상치)**
    - 극단값 탐지 후 제거/클리핑/대체
    - 튀는 값 하나가 평균/분산을 망칠 수 있음
    
- **Data Scaling(스케일링)**
    - 변수 단위/크기가 다르면 모델이 큰 값에 끌려감
    
- **Normalization(정규화 0~1)**
    - 크기에 민감한 알고리즘(KNN, 신경망 등)에 유리
    
- **Standardization(표준화, z-score)**
    - 평균 0, 분산 1로 변환 (분포 중심 맞추기)
    
- **Down-sampling(다운샘플링)**
    - 샘플 수/레이트를 줄여 계산·저장·대역폭 절감
    
- **Up-sampling(업샘플링)**
    - 샘플 레이트를 올리거나, 클래스 불균형을 맞춤(복제/합성)
    
- **Noise Filtering(노이즈 필터링)**
    - 센서의 고주파 잡음을 줄임(저역통과 등)
    
- **Smoothing(스무딩)**
    - 이동평균 등으로 단기 흔들림 완화
    
- **Encoding(인코딩)**
    - 범주형을 숫자로(원핫, 라벨인코딩)

## 8. Normalize/Standardize & Down Sampling

- 온도 데이터 예시 (Noise, Outliers, Gaps)

<img width="1250" height="416" alt="image" src="https://github.com/user-attachments/assets/527c964b-d161-43d3-8853-2894b57cf194" />

- 빨간 선 온도 시계열에
    - **튀는 값(outlier)** 표시(X)
    - 노이즈/빈 구간(gap)도 있는 “현실 데이터” 예시

- 스케일링 전/후 분포

<img width="624" height="436" alt="image" src="https://github.com/user-attachments/assets/435a2bfe-17d5-473d-bc22-6ebfaf71d954" />

- **Unscaled(원본)**: 값 범위가 한쪽으로 몰려있거나 스케일이 큼
- **Normalized(0~1)**: 범위 맞춰져서 모델 입력이 안정적
- **Standardized(z-score)**: 평균 0 중심으로 분포 비교가 쉬움

- Down Sampling 비교

<img width="654" height="436" alt="image" src="https://github.com/user-attachments/assets/9a81c166-88e5-414e-b9c1-031e7e50318a" />

- 원래 100Hz 같은 데이터를 25Hz/10Hz로 줄이는 느낌
- 방법(예시):
    - 단순 간격 샘플링
    - 이동평균 후 샘플링(노이즈 줄이고 줄이기)
- 언제 사용되는가
    - 엣지 디바이스/무선 전송에서는 데이터가 너무 크면 부담됨.
    - 단, **너무 줄이면 중요한 패턴(진동, 충격)이 사라질 수 있음**
        
        → “관심 주파수/이벤트 길이”를 보고 정해야 함.
        

## 9. Data Drift vs Concept Drift

- **Data Drift(데이터 드리프트)**
    
    입력 데이터 분포가 시간이 지나며 변함. 하지만 “문제 자체(라벨 기준)”는 같음.
    
- **Concept Drift(컨셉 드리프트)**
    
    입력과 라벨 사이의 **관계 자체**가 변함.
    

<img width="982" height="550" alt="image" src="https://github.com/user-attachments/assets/c92bbacb-ebf2-44cb-8ec7-d4590d0eb68e" />

- 왼쪽(Data Drift): 같은 태스크인데 “입력 분포”가 이동
    
    예: 센서가 낡아서 전체 값이 조금씩 커짐(캘리브레이션 변화)
    
- 오른쪽(Concept Drift): 결정 경계(Decision boundary)가 바뀜
    
    예: 사용자 행동 패턴이 바뀌어서 “같은 입력”이라도 라벨 기준이 달라짐
    

- Data drift 예:
    - 겨울/여름 환경 변화로 온도 센서 분포 이동
    - 새로운 기종 센서로 교체해서 측정값 스케일이 달라짐
- Concept drift 예:
    - 스팸 메일 패턴이 바뀌어서 기존 규칙이 통하지 않음
    - 공장 라인이 바뀌어 불량의 정의/원인이 바뀜
        
        → 그래서 운영 단계에서 **모델 모니터링/재학습**이 필요함.
        

## 10. Noise Removal (노이즈 제거)

- 필터링 적용:
    - Short-window moving average: 랜덤 지터(짧은 흔들림) 완화
    - Long-window exponential(지수) smoothing: 느린 바이어스 추적
    - 추정한 바이어스를 원신호에서 빼서 보정

- 절차:
    1. 명백한 아티팩트 제거(스파이크, 범위 밖)
    2. 고주파 지터 제거(필터/스무딩)
    3. 바이어스/드리프트 보정(느린 평균 빼기)
    4. 정규화/스케일 (예: 센서 범위가 ±4g면 그에 맞게 클리핑)
    

<img width="1196" height="456" alt="image" src="https://github.com/user-attachments/assets/7cba8c57-a057-4910-91ed-2c7629a0bd25" />

- **Noisy**: 원본에 잡음이 섞여 들쭉날쭉
- **Corrected**: 스무딩/보정 후 더 매끈하고 기준선이 안정
- 이런 전처리 없이 모델에 넣으면 모델이 “노이즈를 특징으로 착각”하기 쉬움.

## 11. Multiple M5Core2 → Master RPI (MQTT)

<img width="926" height="528" alt="image" src="https://github.com/user-attachments/assets/b23ac285-29b7-445f-bc58-51db06179a06" />

- 왼쪽 (publishers): 여러 M5Core2(Lab_A, Lab_B …)가 각자 Wi-Fi로 데이터 발행
- 가운데 (broker): RPI Zero W에서 Mosquitto가 **허브(브로커)** 역할, 포트 1883 수신
- 오른쪽(consumer): Python 스크립트(consumer)가 토픽 구독해서
    - 들어오는 데이터를 모아(aggregated stream)
    - `loc` 태그로 필터링하고
    - 평균을 계산해 터미널에 출력

- 데이터가 “각자 따로따로” 들어오면 분석이 힘듦 → 브로커로 중앙집중화
- Python consumer가 하는 일은 보통:
    - 파싱(JSON 등)
    - 라우팅/필터링(장소, 기기ID)
    - 간단 통계(평균, max)
    - 저장(DB/파일)
    - 이상 감지(임계치 알람)

## 12. Multiple M5Core2 & RPIs → Master RPI

- Many-to-One 분산 IoT 아키텍처
- 서로 다른 하드웨어(마이크로컨트롤러 + 싱글보드컴퓨터)가 섞인 네트워크에서
- 환경 모니터링 데이터를 **단일 대시보드/분석 지점으로 중앙화**

<img width="1178" height="584" alt="image" src="https://github.com/user-attachments/assets/fb7a2b65-d040-4efe-b536-f1584661d38d" />

- 현장에서는 장비가 다 같은 게 아니라:
    - 어떤 곳은 M5Core2 같은 MCU,
    - 어떤 곳은 RPI가 센서 여러 개 달고 로컬 처리,
    - 어떤 곳은 다른 게이트웨이
        
        이런 식으로 섞임.
        
- MQTT 같은 pub/sub 구조는 이런 상황에서 특히 강함:
    - “누가 보내든” 토픽만 맞으면 중앙에서 처리 가능

---

# 오디오 수집 및 특징 추출 실험 보고서 (M5Stack + Python 분석)

<img width="1040" height="750" alt="image" src="https://github.com/user-attachments/assets/bb3333f5-6033-4ee9-a236-091981e733b6" />

## 1. 실험 개요

### (1) 목적

본 실험의 목적은 Arduino 기반 M5Stack(Core2)의 마이크로 오디오 데이터를 WAV 형식으로 수집하고, PC 환경에서 신호 분석을 통해 다음 정보를 확인하는 것이다.

1. 시간영역 파형(Waveform)을 통해 소리 발생 구간과 진폭 변화를 파악한다.
2. 주파수영역 스펙트로그램(Spectrogram)을 통해 소리의 주파수 분포 및 시간에 따른 변화(비정상성)를 분석한다.
3. MFCC(Mel-Frequency Cepstral Coefficients)를 추출하여 음성/환경소리 분류 등에 활용 가능한 특징 벡터의 형태를 확인한다.

### (2) 장비 및 소프트웨어

- 하드웨어: M5Stack(Core2) 마이크(Arduino 스케치로 녹음), WAV 파일 생성
- 분석 환경: Python (librosa, numpy, matplotlib)
- 분석 출력: Waveform, Spectrogram(dB), MFCC(n_mfcc=13)

---

## 2. 실험 방법

### (1) 데이터 수집

- M5Stack에서 약 30초 내외로 녹음 후 WAV 파일로 저장
- 생성된 파일을 PC로 옮겨 Python에서 로드하여 분석 수행

### (2) 분석 절차

1. librosa로 오디오 로드(원본 샘플레이트 유지)
2. Waveform 출력(시간에 따른 진폭 변화 확인)
3. STFT 계산 후 dB 스펙트로그램 시각화(시간-주파수 에너지 분포 확인)
4. MFCC 13차원(n_mfcc=13) 특징 추출 및 시각화(시간-계수 히트맵 형태)

---

## 3. 결과 및 분석

### (1) Waveform(시간영역) 분석

1. 시작부 임펄스(0초 부근)
- 0초 근처에서 진폭이 ±1에 가까운 큰 스파이크가 나타난다.
- 이는 녹음 시작 시 버튼/기기 접촉에 의한 충격, 또는 입력단 포화(클리핑) 가능성을 시사한다.
- 보고서 관점에서는 “시작부 트랜지언트 제거(초기 0.2~0.5초 트림)”가 필요하다고 정리할 수 있다.

1. 구간별 활동(소리 이벤트) 분포
- 약 4~7초: 비교적 큰 이벤트가 한 번 나타나며 에너지가 증가한다.
- 약 10~17초: 짧은 피크가 빈번하게 발생하여 단발성 소리가 반복되는 양상이 보인다.
- 약 19~26초: 평균 진폭이 더 커지고 비교적 지속적인 활동이 이어진다.
- 약 27초 이후: 진폭이 급격히 줄어들며 무음에 가까운 구간으로 이동한다.

1. 해석
- 전체 신호는 “무음/약한 소리 → 단발 이벤트 반복 → 지속적 활동”으로 변화하는 비정상(Non-stationary) 신호이며, 한 가지 소리만 계속 난 것이 아니라 시간에 따라 소리 특성이 달라졌다.

---

### (2) Spectrogram(주파수영역) 분석

1. 주요 에너지 대역
- 전반적으로 저주파~중주파(대략 0~2 kHz) 영역이 더 밝게 나타나며 에너지가 집중된다.
- 2~4 kHz 대역도 일부 구간에서 뚜렷한 에너지가 관찰된다.
- 6~8 kHz 고주파 영역은 상대적으로 약하지만, 특정 순간 이벤트에서는 얇게 나타난다.

1. 수직 패턴(트랜지언트)
- 스펙트로그램에 시간축 방향으로 얇은 수직 줄이 반복적으로 등장한다.
- 이는 박수/클릭/타격음 같은 짧은 충격성 소리 또는 순간 소리처럼 “짧은 시간에 넓은 주파수로 에너지가 퍼지는” 트랜지언트 이벤트의 특징이다.
- 파형에서 10~17초 구간에 짧은 피크가 반복되는 것과 대응된다.

1. 19~26초 구간의 변화
- 19초 이후에는 저~중주파가 더 연속적으로 밝아지며, 특정 대역이 지속적으로 유지되는 경향이 강화된다.
- 단발성 이벤트만 있는 구간보다 “지속 발성(말) 또는 지속적인 환경 소음”이 포함됐을 가능성이 높다.

---

### (3) MFCC(n_mfcc=13) 분석

1. MFCC 플롯의 의미
- MFCC는 멜 스케일 기반 스펙트럼(귀의 주파수 인지 방식에 맞춘 대역)을 압축한 특징값이며, 음성/소리 분류에서 대표적으로 사용된다.
- 플롯의 세로축은 13개 MFCC 계수, 가로축은 시간 프레임이다. 색은 해당 계수의 크기(상대적 특징 강도)를 나타낸다.

1. 관찰 포인트
- 시간에 따라 MFCC 패턴이 완전히 일정하지 않고, 특정 구간에서 계수들이 함께 변하는 흐름이 보인다.
- 특히 활동이 증가하는 구간(대략 10초 이후, 19~26초 등)에서 MFCC 패턴이 더 두드러지게 변하며, 이는 소리의 스펙트럼 구조가 시간에 따라 달라졌음을 의미한다.
- 시작부의 큰 임펄스(0초 부근)는 MFCC에도 강한 특이값을 줄 수 있어, 특징 추출 안정성을 위해 초기 트림이 권장된다.

1. 해석
- 본 데이터는 최소 2~3가지 서로 다른 음향 상태(무음/단발 이벤트/지속 소리)를 포함하고 있고, MFCC는 이 차이를 수치적으로 표현할 수 있는 형태로 추출되었다.
- 따라서 라벨링(예: “무음”, “클릭/박수”, “말소리/지속소음”)만 수행하면 분류 모델 입력 특징으로 활용 가능한 구조이다.

---

## 4. 결론

M5Stack(Core2)에서 수집한 오디오를 Waveform, Spectrogram, MFCC로 분석한 결과, 녹음 시작부에 임펄스성 잡음이 존재하며 이후 구간별로 소리의 형태가 변화하는 비정상 신호임을 확인하였다. 스펙트로그램에서는 에너지가 저~중주파 대역에 주로 집중되고 트랜지언트 이벤트가 다수 관찰되어 단발성 소리 이벤트가 포함된 것으로 판단된다. MFCC 13차원 특징은 시간에 따라 패턴 변화를 보여, 추후 음성/환경소리 분류를 위한 특징 벡터로 활용 가능함을 확인하였다.

---

## 5. 개선 및 후속 실험 제안

1. 초기 0~0.5초 트림으로 임펄스 제거 후 특징 추출(정확도/안정성 향상)
2. 저주파 손잡음이 문제면 80~100 Hz 하이패스 필터 적용 검토
3. MFCC에 델타/델타델타(변화량) 추가하면 분류 성능이 보통 더 좋아짐
4. 동일 환경에서 여러 번 녹음 후 라벨링하여 데이터셋 구축(클래스별 20개 이상 권장)
# 스마트 분리수거 쓰레기통 · IoT 텀 프로젝트

> 2026년 1학기 사물인터넷 수업 · 2인 팀 프로젝트

쓰레기를 센서 앞에 가져다 대면 카메라가 사진을 찍고, YOLO가 무엇인지 알아본 뒤 **LCD 화면 · LED · 부저**로 어느 분리수거함에 버려야 하는지 알려 주는 쓰레기통입니다.
지금까지 버려진 쓰레기의 종류와 개수는 Google Sheets에 쌓이고, 대기 화면에 누적 현황으로 표시됩니다.

<p>
  <img src="docs/images/lcd_phone.jpg" width="49%" alt="휴대폰을 인식해 전자제품 수거함을 안내하는 LCD 화면">
  <img src="docs/images/waiting_screen.jpg" width="49%" alt="Google Sheets 누적 값을 보여 주는 대기 화면">
</p>

[▶ 시연 영상 (종이 · 캔 · 휴대폰 감지)](docs/images/demo.mp4)

## 동작 흐름

```
모션 센서 (2초 이상 감지)
   → 카메라 촬영 (/home/<user>/photos/capture_<시간>.jpg)
   → YOLOv8 추론 (신뢰도 60% 이상만 사용)
   → Google Sheets에 [시간, 객체명, 신뢰도, 파일 경로] 기록
   → LCD에 사진 + 이름 + 분리수거 안내 출력, 해당 LED 점등, 부저 1.5초
   → 5초 뒤 대기 화면(누적 현황 상위 6개)으로 복귀
```

## 하드웨어 구성

<p>
  <img src="docs/images/hardware_setup.jpg" width="57%" alt="상자 위 브레드보드와 라즈베리파이, 옆의 LCD까지 연결한 전체 구성">
  <img src="docs/images/box_inside.jpg" width="40%" alt="상자 안쪽 천장의 조명과 PIR 모션 센서">
</p>

> 왼쪽: 상자 위에 라즈베리파이 · 브레드보드(LED)를 올리고 옆에 LCD를 연결한 전체 구성 · 오른쪽: 상자 안쪽에 달린 조명과 PIR 모션 센서

| 부품 | 연결 (BCM) | 역할 |
|---|---|---|
| Raspberry Pi | – | 전체 제어, YOLO 추론 |
| PIR 모션 센서 | GPIO17 | 쓰레기를 가져다 댄 것을 감지 |
| 카메라 모듈 (picamera2) | CSI | 사진 촬영 |
| LCD (1024×600) | HDMI | pygame으로 안내 · 누적 현황 표시 |
| 부저 (TonalBuzzer) | GPIO27 | 인식 완료 알림 (A4음 1.5초) |
| 종이 LED | GPIO5 (핀 29) | 종이 분리수거 |
| 캔/페트병 LED | GPIO6 (핀 31) | 캔 · 플라스틱 · 유리 |
| 전자기기 LED | GPIO13 (핀 33) | 전자제품 수거함 |

## 분류 기준

YOLO 기본 모델(COCO 데이터셋)의 클래스를 분리수거함 세 가지로 묶었습니다. 목록에 없는 객체는 인식되어도 무시하고 시트에도 기록하지 않습니다.

| LED | YOLO 클래스 |
|---|---|
| 캔/페트병 | bottle, cup, wine glass |
| 종이 | book |
| 전자기기 | laptop, cell phone, keyboard, mouse, remote, tv, microwave, oven, toaster, refrigerator, hair drier |
| (없음) | person: "쓰레기 아님!" 표시, 기록 안 함 |

## 인식 화면

<p>
  <img src="docs/images/lcd_laptop.jpg" width="49%" alt="노트북 인식 화면">
  <img src="docs/images/lcd_cup.jpg" width="49%" alt="컵 인식 화면">
</p>

> 위 사진은 6/1 중간 버전 화면입니다. 최종 버전에서는 촬영한 사진을 화면 왼쪽에 함께 보여 줍니다.

## 트러블슈팅

### 1. 엉뚱한 사물로 인식됨

| 오인식 사례 | 정상 인식 사례 |
|---|---|
| <img src="docs/images/ts_before_capture.jpg" width="320"> | <img src="docs/images/ts_after_capture.jpg" width="320"> |
| <img src="docs/images/ts_before_result.png" width="380"> | <img src="docs/images/ts_after_result.png" width="380"> |
| `chair (62%)`로 잘못 인식 | `laptop (94%)`, `cell phone (86%)` 정상 인식 |

- **문제**: 기본 설정에서는 사물을 엉뚱한 클래스로 인식하는 경우가 잦았습니다.
- **해결**: 신뢰도 60% 미만인 결과는 버리도록 `conf=0.6`을 적용하고, 모델을 YOLOv8n → v8s → **v8m**으로 키워 인식률을 높였습니다.

### 2. 모션 센서가 너무 예민함

- **문제**: 센서 앞을 지나가기만 해도 사진이 찍혀 불필요한 추론이 반복됐습니다.
- **해결**: 모션이 **2초 이상** 이어질 때만 촬영하고(`MOTION_THRESHOLD = 2.0`), 촬영 후 **5초** 동안은 다시 찍지 않게(`COOLDOWN = 5.0`) 했습니다.

```python
if pir.motion_detected:
    if motion_start is None:
        motion_start = now
    if (now - motion_start >= MOTION_THRESHOLD) and (now - last_capture >= COOLDOWN):
        cam.capture_file(filename)
        ...
else:
    motion_start = None
```

### 3. 쓰레기 전용 모델 적용 실패

- **시도**: Roboflow의 쓰레기 전용 모델을 API로 받아, Roboflow가 판단하지 못한 것을 YOLO가 보완하게 하려고 했습니다. 캔 데이터셋으로 직접 커스터마이징도 시도했습니다.
- **결과**: Roboflow가 엉터리 값을 반환했고, 라즈베리파이에서 학습 · 실행 중 기기가 계속 다운됐습니다.
- **결정**: 일정 안에서는 기본 모델을 더 큰 버전(v8m)으로 바꾸는 데까지만 개선하기로 했습니다.

## 중간 버전 → 최종 버전

- LED 4개(캔 / 플라스틱 / 일반 / 전자기기) → **3개(종이 / 캔·페트병 / 전자기기)** 로 재구성
- 인식 클래스 5개 → **17개**로 확장 (cup, wine glass, keyboard, mouse, remote, tv, 주방가전 등)
- LCD 결과 화면에 촬영 사진(300×250)을 함께 표시
- 일반 쓰레기 카테고리 제거: 분류 목록에 없는 객체는 기록하지 않음

이전 코드는 [`tempproject/motion_capture_backup.py`](tempproject/motion_capture_backup.py)에 남겨 두었습니다.

## 역할

| 이름 | 맡은 일 |
|---|---|
| 김선욱 | 프로젝트 기획 · 자료 조사, 코드 작성, 노션 기록, **데모 시연 준비, 하드웨어 모듈 정비** |
| 팀원 1 | 프로젝트 기획 · 자료 조사, 코드 작성, 노션 기록, PPT 작성, 코드 리뷰 |

대부분의 작업은 함께 의논하며 진행했습니다.

## 사용 기술

Python · Raspberry Pi · gpiozero · picamera2 · ultralytics (YOLOv8m) · gspread + Google 서비스 계정 · pygame

## 폴더 구성

| 폴더 | 내용 |
|---|---|
| [`tempproject/`](tempproject) | **텀 프로젝트 최종 코드** (`motion_capture.py`) |
| [`hw01/`](hw01) | LED 깜빡이기 (GPIO14) |
| [`hw02/`](hw02) | 버튼으로 LED 제어 (GPIO4 → GPIO14) |
| [`hw03/`](hw03) | PIR 모션 감지 시 카메라 촬영 (GPIO17) |
| [`hw04/`](hw04) | Flask 웹서버로 GPIO 제어 (GPIO23/24) |
| [`hw05/`](hw05) | Home Assistant 설정 + rpi_gpio 커스텀 컴포넌트 |
| [`hw06/`](hw06) | YOLO 객체 인식 실습 (차량 · 버스 · 번호판) |
| [`docs/images/`](docs/images) | README 사진 · 시연 영상 |

## 실행 메모

- Google 서비스 계정 키(`credentials.json`)는 라즈베리파이에만 두고 저장소에는 올리지 않습니다.
- 한글 표시를 위해 나눔고딕 폰트(`/usr/share/fonts/truetype/nanum/NanumGothic.ttf`)가 필요합니다.
- YOLO 가중치(`yolov8m.pt`)는 ultralytics가 처음 실행할 때 내려받습니다.

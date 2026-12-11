# 스마트 거울

라즈베리 파이에 센서를 연결해 만든 스마트 거울 미니 프로젝트입니다. Flask 웹 페이지에 카메라 스트리밍 화면과 현재 온도·습도를 띄우고, 온습도에 맞는 안내 문구(땀, 화장이 무너지거나 들뜨는지)를 보여 줍니다. 따로 돌리는 스크립트는 사람이 가까이 오면 주변 밝기에 맞춰 LED를 켭니다.

- 기간: 2022.11
- 계기: 모바일 스마트 시스템 미니 프로젝트
- 기술: Python 3.9, Flask(Jinja2 템플릿), RPi.GPIO, Adafruit Blinka·HTU21D(온습도 센서), Adafruit_MCP3008(ADC), picamera

## 구성

| 경로 | 내용 |
| --- | --- |
| `main.py` | Flask 서버(포트 8080). `/index`에서 온도·습도를 읽어 `templates/index.html`에 넘깁니다. |
| `temperatureManager.py` | HTU21D 센서(I2C)에서 온도·습도를 읽습니다. |
| `circuit.py` | 초음파 센서 거리 측정, MCP3008로 조도 측정, LED 두 개 PWM 밝기 조절 |
| `controller.py` | 거리가 20cm 이하이면 LED를 켜고, 조도 값이 500 이하면 밝기 100, 넘으면 10으로 둡니다. 멀어지면 끕니다. |
| `templates/index.html` | 스트리밍 화면, 현재 온도·습도, 온도 구간별 습도 안내 문구 |
| `static/` | jpg 파일 5개 (코드에서 쓰지 않음) |
| `requirements.txt` | 코드가 불러오는 패키지 목록 |

### 연결 핀 (BCM 번호)

| 부품 | 핀 |
| --- | --- |
| 초음파 센서 | TRIG 20, ECHO 16 |
| LED | 초록 5, 빨강 6 |
| MCP3008 | CLK 11, CS 8, MISO 9, MOSI 10 (조도 값은 채널 0) |
| HTU21D | SDA 2, SCL 3 |

## 실행 방법

라즈베리 파이에서 실행합니다. HTU21D를 I2C로 읽으므로 라즈베리 파이 설정에서 I2C를 켜 둡니다.

```
pip install -r requirements.txt
python main.py
```

브라우저에서 `http://<라즈베리 파이 주소>:8080/index`를 엽니다. LED 제어는 다른 터미널에서 `python controller.py`로 따로 실행합니다.

스트리밍 화면은 `templates/index.html`에 적힌 `http://192.168.137.205:8090/?action=stream` 주소를 그대로 불러옵니다. 이 스트리밍 서버는 저장소에 없으므로, 쓰려면 따로 띄우고 주소를 바꿔야 합니다.

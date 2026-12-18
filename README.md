# 전기차 충전 예약 · GPT 번호판 인식 연동

카메라에서 촬영한 한 장의 이미지가 차량 번호와 예약 승인 결과로 바뀌는 과정을 다룹니다. GPT 기반 인식과 외부 HTTP 인식 서비스를 같은 예약 API에 연결할 수 있습니다.

[인식 요청 처리](backend/app/routers/plates.py) · [카메라 워커 구현](camera-capture/main.py) · [전체 시스템 보고서](report-totalsystem/total-system-report.md)

## 1. 서비스 간 요청 경로

| 순서 | 호출 | 요청 내용 | 판단할 결과 |
| --- | --- | --- | --- |
| 1 | `POST /api/license-plates` | 이미지 파일을 `image` 필드로 전송 | 번호판을 읽었는가? |
| 2 | `POST /api/plates/match` | 인식한 `plate`와 촬영 시각 `timestamp` | 그 시각에 유효한 예약인가? |
| 3 | 시리얼 전송 | 승인 결과와 장치 설정 | 연결한 장치가 신호를 받았는가? |

번호 인식이 성공해도 매칭은 실패할 수 있습니다. [인식 처리](backend/app/routers/plates.py)와 [예약 판정](backend/app/routers/reservations.py)을 따로 검사할 수 있게 구성했습니다.

## 2. 인식 방식 선택

| 방식 | 서버 설정 | 데이터 흐름 |
| --- | --- | --- |
| GPT API | `PLATE_SERVICE_MODE=gptapi`, `OPENAI_API_KEY` | 이미지가 설정한 모델로 전송됩니다. `PLATE_OPENAI_MODEL`로 모델을 지정합니다. |
| 별도 HTTP 서비스 | `PLATE_SERVICE_MODE=http`, `PLATE_SERVICE_URL` | 업로드한 이미지를 [외부 인식 서비스](docs/plate-service.md)에 전달합니다. |

카메라 워커가 이미지를 보내는 주소와 예약 서버가 추론을 위임하는 주소를 구분하세요. 예를 들어 워커는 `http://localhost:8000/api/license-plates`를 호출하고, HTTP 모드의 서버는 `http://127.0.0.1:8001/v1/recognize`를 호출합니다. 예약 서버가 자기 자신을 다시 호출하지 않도록 서버의 `PLATE_SERVICE_URL`을 확인합니다.

GPT 모드는 이미지가 외부로 전송되고 호출 비용이 발생할 수 있습니다. 서버 환경 변수는 실행 전에 설정합니다.

## 3. 예약 서버와 두 화면 실행

Python, Node.js, npm을 준비하고 저장소 루트에서 실행합니다. [설치 스크립트](setup.sh)가 Python 가상환경과 웹 의존성을 준비합니다. 데모 데이터는 별도 SQLite 파일에 저장합니다.

```sh
bash setup.sh
DATABASE_URL=sqlite:///./demo-local.db AUTO_SEED_SESSIONS=1 bash run.sh
```

Windows에서는 [setup.ps1](setup.ps1)과 [run.ps1](run.ps1)을 순서대로 실행할 수 있습니다. 접속 주소는 각 Vite 서버가 출력한 값을 사용하세요. 관리자 설정과 허용 주소는 [환경 설정](backend/app/config.py)에서 확인합니다.

| 구성 요소 | 확인 방법 |
| --- | --- |
| [FastAPI 서버](backend/app/main.py) | `http://localhost:8000/health`가 `ok`를 반환하는지 확인합니다. |
| [사용자 화면](user-front/) | 테스트 차량으로 빈 시간대를 예약합니다. |
| [관리자 화면](admin-front/) | 같은 세션, 차량, 시간대의 예약이 나타나는지 확인합니다. |

웹에서만 요청이 실패하면 `VITE_API_BASE`가 서버 주소를 가리키는지, 실제 Vite 포트가 `CORS_ORIGINS`에 들어 있는지 확인하세요.

## 4. 이미지 한 장으로 구간별 확인

테스트 이미지를 저장소 루트에서 전송합니다.

```sh
curl -F "image=@example.jpg" http://localhost:8000/api/license-plates
```

응답에서 인식한 차량 번호를 확인한 뒤 예약 판정을 별도로 요청합니다.

아래 예시의 `plate`와 `timestamp`를 테스트 예약의 차량 번호와 시간으로 바꾸세요. 시각에 포함된 `+09:00`은 한국 시간임을 나타냅니다.

```sh
curl -H 'Content-Type: application/json' -d '{"plate":"12가3456","timestamp":"2026-06-01T14:15:00+09:00"}' http://localhost:8000/api/plates/match
```

[테스트 기록](docs/plate-match-verification.md)처럼 `match`가 참인 경우에만 장치 제어로 넘어갑니다. 자동 촬영을 연결하기 전에 [워커](camera-capture/README.md)의 `--recognition-url`과 `--match-url`을 확인합니다. `--report-dir`의 실행 기록과 [펌웨어](total_system/total_system.ino)의 수신 상태를 대조하면 인식 실패와 시리얼 전송 실패를 구분할 수 있습니다.

# 전기차 충전 예약 · GPT 번호판 인식 연동

카메라에서 촬영한 한 장의 이미지가 차량 번호와 예약 승인 결과로 바뀌는 과정을 다룹니다. GPT 기반 인식과 외부 HTTP 인식 서비스를 같은 예약 API에 연결할 수 있습니다.

[인식 요청 처리](backend/app/routers/plates.py) · [카메라 워커 구현](camera-capture/main.py) · [전체 시스템 보고서](report-totalsystem/total-system-report.md)

**인식과 인증을 따로 확인하세요.** 인식 단계가 성공해도 차량 번호나 촬영 시각이 예약과 맞지 않으면 충전 승인 단계에서 실패합니다. 외부 API 모드는 이미지가 외부로 전송되고 호출 비용이 발생할 수 있습니다.

## 예약 화면 실행

Python, Node.js와 npm을 준비합니다. 아래 명령은 저장소 루트에서 실행합니다. 로컬 데모에서는 별도의 SQLite 파일을 사용하고 관리자 계정 정보는 [서버 설정](backend/app/config.py)에 맞춰 환경 변수로 지정하세요.

```sh
bash setup.sh
DATABASE_URL=sqlite:///./demo-local.db AUTO_SEED_SESSIONS=1 bash run.sh
```

Windows PowerShell에서는 [setup.ps1](setup.ps1)과 [run.ps1](run.ps1)을 순서대로 실행할 수 있습니다. 두 Vite 서버의 실제 주소는 터미널에 표시됩니다. 포트가 바뀌면 `CORS_ORIGINS`와 `VITE_API_BASE`를 확인하세요.

| 확인 지점 | 기대하는 동작 |
| --- | --- |
| `http://localhost:8000/health` | FastAPI 서버가 `ok` 상태를 반환합니다. |
| [사용자 화면](user-front/) | 빈 시간대를 선택해 예약하고 내역을 조회합니다. |
| [관리자 화면](admin-front/) | 같은 세션과 시간대에 해당 예약이 표시됩니다. |
| [예약 API](backend/app/routers/reservations.py) | 예약을 취소하면 사용 가능한 시간대에 다시 나타납니다. |

예약 데이터는 UTC로 처리하고 화면은 `BUSINESS_TIMEZONE`에 맞춰 표시합니다. 기본 시간대는 `Asia/Seoul`입니다.

## 인식 서비스 선택

| 모드 | 준비할 설정 |
| --- | --- |
| `PLATE_SERVICE_MODE=gptapi` | 서버 환경에서 `OPENAI_API_KEY`를 설정합니다. 모델은 `PLATE_OPENAI_MODEL`로 선택합니다. |
| `PLATE_SERVICE_MODE=http` | `PLATE_SERVICE_URL`에 별도 인식 서버의 전체 URL을 지정합니다. 예를 들어 `http://127.0.0.1:8001/v1/recognize`를 사용합니다. |

HTTP 모드에서 URL을 예약 서버 자신의 `/api/license-plates`로 지정하면 요청이 반복될 수 있습니다. [인식 서비스 규격](docs/plate-service.md)과 외부 서버의 응답 형식을 맞추세요.

## 번호판과 예약 대조

[인식 라우터](backend/app/routers/plates.py)는 `POST /api/license-plates`로 이미지를 받습니다. 인식한 번호와 촬영 시각을 `POST /api/plates/match`에 전달하면 서버가 해당 시간대의 예약을 찾습니다.

[매칭 검증 기록](docs/plate-match-verification.md)에서 일치한 경우와 실패한 경우를 비교할 수 있습니다. 인식 문자열이 맞는데도 예약이 조회되지 않으면 촬영 시각, 시간대, 예약 시작·종료 시각부터 확인하세요.

## 카메라와 하드웨어

- [카메라 워커](camera-capture/README.md)에서 `--list-cameras`로 촬영 장치를 확인합니다. `--skip-firebase`는 Firebase 신호 대기만 건너뜁니다. 인식 서버와 카메라 설정은 별도로 필요합니다.
- 외부 인식 서비스를 사용할 때는 전송 권한이 있는 테스트 이미지를 준비합니다. 서비스 계정 JSON과 API 키는 프로젝트 밖에서 관리합니다.
- [펌웨어](total_system/total_system.ino)는 예약 매칭 이후 동작하는 XY 스테이지와 충전 제어를 담당합니다. 하드웨어를 연결하기 전에는 웹 예약과 매칭 응답까지만 확인할 수 있습니다.

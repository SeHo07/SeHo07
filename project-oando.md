[← Back to profile](https://github.com/SeHo07)

# O&O — MCM Interactive Store

2026.08 · 멋쟁이사자처럼 중앙해커톤

**Backend**

## Overview

MCM 팝업스토어 방문 행동을 디지털 경험과 연결하는 인터랙티브 리테일 서비스.

MCM 팝업스토어 방문객의 오프라인 행동을 모바일 경험과 연결하는 인터랙티브 리테일 서비스. **입장 → 관람 → 대화 → 분석 → 화보 → 브랜드 지표**가 하나의 데이터 루프로 이어집니다.

| 단계 | 백엔드가 하는 일 |
|---|---|
| 입장 | 로그인 없이 익명 방문 자격(UUID + 방문 토큰)과 뮤즈 번호 발급 |
| 관람 | 상품 조회·체류·클릭·질문 이벤트를 중복 없이 append-only로 저장 |
| 대화 | 지금 보고 있는 상품을 문맥으로 AI 챗봇 응답을 SSE 스트리밍 |
| 분석 | 방문 종료 시 행동을 8개 취향 축으로 점수화해 개인 리포트 생성(비동기) |
| 화보 | 선택 상품·인물 사진·편집 레퍼런스를 결합한 AI 화보 생성(비동기, 상태 폴링) |
| 지표 | 같은 이벤트로 브랜드 관리자용 퍼널·상품 관심 지표 집계 |

## Project details

익명 방문 세션, 행동 이벤트 수집, AI 상담, 취향 리포트, AI 화보 생성, 브랜드 관리자 분석. Django REST Framework, PostgreSQL, Redis, OpenAI API.

## My role — Backend

- 이벤트·방문 세션·챗봇 트리거·화보 흐름 구현과 수정
- 브랜드 관리자 퍼널·상품 지표 API
- 배포: 서버 배포 준비(nginx · systemd · HTTPS · 백업), GitHub Actions 자동 배포, 배포 전 린트·마이그레이션·테스트 게이트
- 보안: 업로드 속도 제한, HTTPS 강제·HSTS, 얼굴 사진 자동 삭제 systemd 타이머, 토큰 만료 3시간 통일
- 품질: HTTP 계약 테스트(인증·IDOR·멱등성·한도) 추가, 잘못된 이벤트 하나가 배치 전체를 날리던 문제와 사실상 발동하지 않던 왕복 조회 트리거 수정

## Design decisions

- **취향은 누적값이 아니라 함수** — 저장하는 것은 원본 이벤트뿐. 지표 정의가 바뀌어도 과거 데이터를 다시 해석할 수 있음
- **클라이언트 UUID `event_id`로 중복 제거** — 재전송이 일어나도 지표가 부풀지 않음
- **LLM은 서버가 고른 후보 안에서만** — 후보 밖 상품·색·진열대를 말하면 폐기하고 폴백
- **Gunicorn gthread 선택** — ASGI에서는 동기 제너레이터가 한 번에 소비돼 SSE 스트리밍이 끊겨, WSGI 스레드 워커 + nginx `proxy_buffering off`로 해결
- **개인정보 최소화** — 실명·이메일·전화번호를 받지 않고 익명 UUID만 사용, 업로드 파일은 크기·MIME·magic bytes까지 검증

## Stack

Python · Django 5.1 · DRF 3.15 · PostgreSQL · Redis · OpenAI API(챗봇·분석·`gpt-image-2`) · Gunicorn · Nginx · GitHub Actions · 184개 테스트 · Ruff

## Links

[Backend](https://github.com/LikeLion-at-DGU/2026-hackathon-1-O-O-BE) · [Frontend](https://github.com/LikeLion-at-DGU/2026-hackathon-1-O-O-frontend)

---
[← All projects](./activities.md#projects)


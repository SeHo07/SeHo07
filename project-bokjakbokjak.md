[← Back to profile](https://github.com/SeHo07)

# 복작복작

2026.11 · 멋쟁이사자처럼 4호선톤

**🏆 대상 (2026.11.22)**

## Overview

룸메이트를 찾는 과정과 함께 생활하는 과정 모두에서 생기는 불편을 해결하는 공동생활 관리 서비스.

생활습관의 언어를 통일하고, 서로의 조율 가능성으로 매칭해 입주 전 오해와 갈등을 줄이는 대학생 룸메이트 매칭 서비스. 같은 학교·성별·기숙사 학생 중 **내 습관과 상대가 허용하는 범위**가 잘 맞는 사람을 추천하고, 대화 단계에서 서로 다른 습관을 규칙으로 미리 정하게 돕습니다.

| | Pain point | Solution |
|---|---|---|
| 룸메이트 찾기 | 생활습관을 모른 채 룸메이트를 정함 | 상황형 설문으로 "내 습관"과 "허용 범위"를 함께 비교해 매칭률 순으로 추천 |
| 첫 대화 | 습관 차이를 먼저 꺼내기 어려움 | 습관이 다른 주제를 AI가 대화 안건으로 만들어 하나씩 정함 |
| 함께 살기 | 살아 보고 나서야 갈등이 드러남 | 최종 매칭 전에 규칙을 정하고, 두 사람이 모두 확정해야 매칭 완료 |

## Project details

룸메이트 매칭, 기존 룸메이트 초대, 공동생활 대시보드, 생활용품 재고, 청소·일정·정산 관리.

## My role — Backend

로그인(Google 학교 계정 `hd` 검증 + 자체 JWT) · 온보딩 · 16문항 상황형 설문 · **매칭 점수 엔진** · 마이페이지 · 체험 로그인 · 설문 결과 공유

## Matching engine

1. **주제별 판정** — 상대의 실제 습관이 내 허용 범위 안이면 1점. 벗어나면 선택지를 실제 값(취침 시각, 알람 횟수, 청소 간격 등)으로 바꿔 벗어난 만큼 감점. 예: 24시 취침 ↔ 23시까지 허용 → 0.67점
2. **가중치** — 모든 카테고리 기본 10점 + 내가 고른 우선순위 보너스(1순위 +12 … 6순위 +0.25)
3. **방향별 점수** — 내 기준으로 본 상대, 상대 기준으로 본 나를 각각 가중 평균
4. **최종 매칭률** — 두 방향의 **조화평균**. 한쪽만 만족하는 조합은 낮게 나옴. 흡연 비허용 ↔ 흡연자는 0.6배
5. "잘 모르겠다"·조건부 허용은 점수와 별도로 **확인 필요** 라벨을 붙여 대화 안건으로 연결

점수와 안건 주제는 엔진이 정하고, AI는 문장만 씁니다. AI가 판정을 바꾸거나 없는 주제를 만들 수 없습니다.

## Design decisions

- **설문 차수(`survey_revision`)로 최신 여부 판단** — AI 분석, 생활습관 요약, Redis 추천 캐시, 안건이 모두 같은 차수로 재사용·재계산을 결정. 재설문 때도 차수를 0으로 되돌리지 않아 옛 분석이 최신처럼 재사용되는 일을 막음
- **동시성** — 안건 동시 확정은 조건부 UPDATE, 최종 확정은 낙관적 락(`@Version`) + 최대 3회 재시도, A↔B 동시 대화 신청은 ID 쌍 UNIQUE로 방 하나만 생성. 멀티스레드 테스트로 확인
- **모듈 경계** — 백엔드 두 명이 인터페이스(`MatchingEngine`, `UserQueryService`, `SurveyProfileQueryService`)로만 연결하고, 구현 전에는 샘플 구현으로 병렬 개발 후 그대로 교체
- **AI 실패 대비** — 응답 형식 검증 후 1회 재시도, 실패하면 설문 기반 기본 문구로 대체(저장하지 않아 다음 조회 때 다시 시도)
- **운영 DB 보호** — Flyway로만 스키마 변경. JPA enum CHECK 제약이 운영에서만 새 알림 저장을 막는 문제를 배포 전에 찾아 마이그레이션으로 정리

## Stack

Java 21 · Spring Boot 4.1 · PostgreSQL · Flyway · Redis · Azure OpenAI · Docker · GitHub Actions · Nginx · Azure VM · JUnit 5 (16개 테이블)

## Links

[팀 GitHub](https://github.com/bokjakbokjak-project) · [Service](https://bok-jak-bok-jak-fe.vercel.app) · [Backend](https://github.com/bokjakbokjak-project/BokJakBokJak_BE) · [Frontend](https://github.com/bokjakbokjak-project/BokJakBokJak_FE)

## Presentation

4호선톤 기획자료 · 21 slides

![Slide 01](https://github.com/user-attachments/assets/d68ac74c-6fee-4a85-8a42-9a3bf6281746)

![Slide 02](https://github.com/user-attachments/assets/482b7f3a-8611-45a7-9194-732cbe38bde4)

![Slide 03](https://github.com/user-attachments/assets/9cb20f40-79d4-4dec-a0d7-0e3a42bbf698)

![Slide 04](https://github.com/user-attachments/assets/f3c4a448-b723-4109-a503-19954a2100b8)

![Slide 05](https://github.com/user-attachments/assets/13a6c766-90a1-42b0-a115-7b84f5dc3b1f)

![Slide 06](https://github.com/user-attachments/assets/707228ff-35f3-4a88-af97-b82dac4933a1)

![Slide 07](https://github.com/user-attachments/assets/90c38534-09da-4124-8951-564045de171d)

![Slide 08](https://github.com/user-attachments/assets/2cc96b05-3b69-437f-9d3c-dab658632640)

![Slide 09](https://github.com/user-attachments/assets/260b7d77-15ac-4ed9-a7db-7793435f409b)

![Slide 10](https://github.com/user-attachments/assets/2760bd55-d749-4168-8da6-42fe1d45722d)

![Slide 11](https://github.com/user-attachments/assets/d694c5c7-c092-41f0-b0e4-bf5ac0e3fbd4)

![Slide 12](https://github.com/user-attachments/assets/e023f424-a283-4135-9644-525ddec6a237)

![Slide 13](https://github.com/user-attachments/assets/8ef3c690-d64a-44ad-b6ba-c2e2fdf1c73a)

![Slide 14](https://github.com/user-attachments/assets/93f35115-c1d7-4670-a8dc-897a72d7ebff)

![Slide 15](https://github.com/user-attachments/assets/8e5946f8-4e09-4448-96be-69be8cf75094)

![Slide 16](https://github.com/user-attachments/assets/fc814747-ba52-4992-9de7-111a6a10052f)

![Slide 17](https://github.com/user-attachments/assets/93c6017e-7aa4-44fe-96d7-ae8d54e41a4f)

![Slide 18](https://github.com/user-attachments/assets/85e838b1-deda-4763-9ded-2b95ba7467f3)

![Slide 19](https://github.com/user-attachments/assets/7512e59d-d850-4a3f-a75f-ad22c8baa0e9)

![Slide 20](https://github.com/user-attachments/assets/94fcf5dc-a9b9-487a-88ca-3b65199ae247)

![Slide 21](https://github.com/user-attachments/assets/0f9de37e-3bc9-47c8-bbcc-78d750e4efb0)

---
[← All projects](./activities.md#projects)


[← Back to profile](https://github.com/SeHo07)

# 다믿어?

2026.11 · 제6회 Uni-DTHON · 할루 팀

**🥇 금상 (2위) · Backend & 서비스 기획**

## Overview

AI가 제시하는 두 답변 중 지어낸 답을 구별하며 검증 능력을 기르는 모바일 2지선다 게임.

AI가 내민 두 답 중 **지어낸 쪽을 골라내는** 모바일 2지선다 게임. 그럴듯한 AI 답변을 그대로 믿지 않고 검증하는 습관을 게임으로 기릅니다.

- **데일리 퀴즈** — 매일 한 판, 연속 기록과 달력
- **실전 게임 · 연승 챌린지** — 연승 랭킹, 연속 데일리 랭킹
- **오답노트** — 틀린 문제와 메모 저장
- **약점 유형 · 성장 통계** — 내가 자주 속는 유형 판정과 성장 추이

## Project details

데일리 퀴즈, 실전 게임, 연승 챌린지, 오답노트, 약점 유형 및 성장 통계. Java 21, Spring Boot, MySQL, JPA, Flyway, Swagger, JUnit.

## My role — Backend

| 영역 | 구현 |
|---|---|
| 프로젝트 기반 | Spring Boot 초기 설정, 이슈·PR 템플릿과 CI, README·CONTRIBUTING, 공통 응답·에러 형식 |
| 게스트 인증 | 로그인 없이 게스트 계정 생성, 모든 요청의 `X-Device-Id`(기기 UUID)를 인터셉터로 검사해 `CurrentUser` 주입 |
| 프로필 | 닉네임 변경과 프로필 조회 |
| 게임 로직 | 유형 판정과 연승·성장 계산, 데일리·판 완료 시 연속 기록과 유형 갱신 |
| 랭킹·챌린지 | 연승 챌린지, 연승 랭킹, 연속 데일리 랭킹 |
| 학습 | 오답노트 조회와 오답 메모 저장, 홈·데일리 달력·나의 성장 API |
| QA 반영 | 유형·성장 판정 기준 보정, 결과 동점 처리, 정답 위치가 한쪽으로 쏠리지 않는 균형 셔플 |

기능마다 테스트 커밋을 짝으로 남겼고, 테스트는 Testcontainers로 실제 MySQL 8.0 컨테이너를 띄워 돌립니다.

## Conventions

- 시간은 DB에 UTC로 저장하고, "오늘"과 날짜 계산은 KST 기준
- DB 변경은 Flyway 파일로만, 이미 머지된 파일은 수정하지 않음
- 배포 환경변수는 GitHub 시크릿으로만 주입

## Stack

Java 21 · Spring Boot 3.5 · MySQL 8.0 · Spring Data JPA · Flyway · springdoc-openapi · JUnit 5 · Testcontainers

## Links

[Backend](https://github.com/2026-UniD-Hackathon-Team8/UniD_8_BE) · [Frontend](https://github.com/2026-UniD-Hackathon-Team8/UniD_8_FE)

---
[← All projects](./activities.md#projects)


[← Back to profile](https://github.com/SeHo07)

# 동국대학교 가을 대동제 — 풀스온

2026.09.29–10.01 · Backend

**Django · 팀 개발**

## Overview

축제 정보, 부스·공연 안내, 참여형 등불, 쿠폰 이벤트, 공지·분실물 정보를 제공하는 웹서비스.

축제 정보, 부스·공연 안내, 참여형 등불, 쿠폰 이벤트, 공지·분실물 정보를 제공하는 웹서비스.

## Project details

**팀 운영 성과 (축제 기간 포함 집계)**

| 지표 | 결과 |
|---|---:|
| Cloudflare IP 기반 방문자 지표 | 약 7,370 |
| 총 요청 | 약 130만 건 |
| 전송량 | 217.58 GB |
| 캐시 전송 비율 | 약 94.9% |
| 신규 가입 | 325명 |
| 등불 작성 참여 | 190명 |
| 등불 작성 | 265개 |
| 쿠폰 발급 | 216건 |
| 스크래치 완료율 | 98.1% |

IP 기반 방문자 지표는 실제 고유 인원과 다를 수 있으며, 요청 수는 페이지·이미지·API 호출을 포함합니다. 운영 통계는 팀 전체 성과입니다.

## My role — 지도·부스 도메인

| 구현 | 내용 |
|---|---|
| 부스 도메인 모델 | 부스·운영 일정 모델과 마이그레이션, 천막 크기와 운영별 배치 정보 |
| 장소 목록·상세 API | 날짜(축제 기간 밖이면 첫날)와 주·야간(16:30 기준) 기본값, 카테고리 필터 |
| 장소 검색 API | 부스·장소 이름 검색 |
| 부스 등불 랭킹 API | 일자별 등불 랭킹, 등불 수 내림차순 → 이름순 정렬 |
| 지도 정보 | 3D 지도 배치를 위한 좌표·높이·회전값을 서버에서 제공, 화장실 성별 구분 |
| 사용자 상태 | 부스 조회 응답에 `has_my_lantern` 실제 값 연결 |

## Team rules

- 담당자가 아니라 **도메인 기준**으로 앱을 나누고, 조회는 `selectors.py`, 상태 변경은 `services.py`
- 등불 생성·삭제와 부스 집계, 쿠폰 발급처럼 함께 성공해야 하는 변경은 하나의 트랜잭션
- 개인 포크 → `develop` PR, 승인자 2명 리뷰 후 머지. ERD 19개 테이블, soft delete 원칙

## Stack

Python · Django 5.2 LTS · DRF · PostgreSQL · Gunicorn · drf-spectacular · pytest · Ruff

## Links

[Backend repository](https://github.com/LikeLion-at-DGU/2026_fall_festival_back)

---
[← All projects](./activities.md#projects)


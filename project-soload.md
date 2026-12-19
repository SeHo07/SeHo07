[← Back to profile](https://github.com/SeHo07)

# Soload — 솔로드

2026.06 · 멋쟁이사자처럼 심바톤

**Backend**

## Overview

혼자 여가를 즐기려는 20대를 위한 혼놀 레벨 기반 장소 추천 서비스.

"혼자 가도 눈치 안 보이는 장소"를 찾는 20대를 위한 혼놀 장소 추천 서비스. 나의 **혼놀 레벨**에 맞는 장소를 추천하고, 후기로 함께 성장합니다.

- 회원가입 후 **혼놀 테스트**로 레벨 부여(병아리 캐릭터가 Lv.1부터 성장)
- 혼자 방문에 특화된 장소 정보: 눈치지수, 1인석·키오스크·콘센트·와이파이, 추천 방문 시간대
- **같은 레벨 사람의 후기만** 모아 보기

## Project details

혼놀 성향 테스트, 장소 추천, 후기, 미션 기반 성장 경험. Python, Django, SQLite, Kakao Maps API.

## My role — Backend

- Profile·Place·Review 모델 설계와 구현, 장소 사진 1:N 관계 재설정
- 카카오 장소 검색 연동 장소 등록·저장 API, 지도 마커에 카테고리 정보
- 메인 카테고리·레벨별 필터, 장소 상세의 같은 레벨 후기 필터
- 장소 카테고리별 후기 폼(태그·방문 목적 그룹화 + 체류 시간), 후기 작성 시 경험치·레벨업과 장소 정보 자동 보정
- 찜, 후기 좋아요·수정·삭제, 유저 프로필·팔로우, 프로필 수정
- 카카오 앱 키를 `.env`로 분리, 시드 데이터 정리

## Stack

Python 3.12 · Django 6.0 · SQLite · Kakao Maps API · HTML/CSS/JavaScript(템플릿)

## Links

[Repository](https://github.com/LikeLion-at-DGU/2026-simba-5team-Honnol_lab)

---
[← All projects](./activities.md#projects)


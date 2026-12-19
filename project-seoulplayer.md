[← Back to profile](https://github.com/SeHo07)

# SeoulPlayer

2026.06 · 서울 플레이업 AI 챌린지

**PM · Unity / C#**

## Overview

Unity 기반 팀 게임 개발 프로젝트.

서울 명소를 배경으로 한 미니게임 모음을 AI와 협업해 만드는 Unity 프로젝트. 명소 11곳을 게임별 폴더로 나눠 여러 사람이 동시에 개발할 수 있게 구성했습니다.

## Project details

프로젝트 관리 및 게임 기능 개발 협업. Unity, C#.

## What I built

| 게임 | 내용 |
|---|---|
| 📚 별마당도서관 | 2.5D 도서관을 탐험하며 책을 찾는 게임. 점수제, 3D 모델 재질을 URP로 변환 |
| 🦦 서울어린이대공원 — 동물 꼬시기 | 횡스크롤 배경에서 동물(수달·코끼리·펭귄·사자·원숭이)을 꼬시는 게임. 길게 눌러 록온 → 떼서 타이밍 판정, 랜덤 미니게임 3종(타이밍·움직이는 초록·연타), 난이도 점증, 다시하기 |
| 공통 | 게임별 슬라이드 도움말, 방향키 순서 미니게임, 한글 폰트(Noto Sans KR) 일괄 적용 메뉴 |

## PM · 협업 환경

- **협업용 저장소 구조** — 명소 11곳 게임별 폴더, Fork & PR 흐름, 씬·프리팹 1인 수정 규칙, `.meta` 커밋 규칙
- **씬 자동 생성기** — 메뉴 한 번으로 플레이 가능한 씬을 만드는 에디터 스크립트(`LibrarySceneBuilder`, `LibraryExploreBuilder`). 팀원이 씬을 손으로 맞추다 깨지는 일을 줄임
- **Git LFS 도입** — 이미지·사운드·3D 모델·폰트를 LFS로 관리하고, 이미지가 안 보일 때 해결법을 README에 정리
- **깃허브 왕초보 가이드** — 처음 깃허브를 쓰는 팀원을 위한 문서와 게임별 셋업 가이드
- 에디터 레이아웃 파일 추적 해제로 불필요한 머지 충돌 제거

## Stack

Unity(URP) · C# · Unity Input System · TextMeshPro · Git LFS

## Links

[Repository](https://github.com/SeHo07/seoulplayer)

---
[← All projects](./activities.md#projects)


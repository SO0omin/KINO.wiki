<div align="center">

<img src="logo.png" width="76" alt="KINO">

### KINO Wiki

영화관 예매 서비스 KINO의 설계 문서입니다<br>
동시성 제어와 결제 안전장치를 어떻게 풀었는지 기록합니다

<br>

[![Screens](https://img.shields.io/badge/SCREENS-1A1A1A?style=for-the-badge)](화면)
[![Setup](https://img.shields.io/badge/SETUP-1A1A1A?style=for-the-badge)](로컬-개발-환경)
[![Architecture](https://img.shields.io/badge/ARCHITECTURE-1A1A1A?style=for-the-badge)](아키텍처)
[![Domain](https://img.shields.io/badge/DOMAIN-1A1A1A?style=for-the-badge)](도메인-모델)

[![Implementation](https://img.shields.io/badge/IMPLEMENTATION-1A1A1A?style=for-the-badge)](핵심-구현)
[![API](https://img.shields.io/badge/API-1A1A1A?style=for-the-badge)](API)
[![Troubleshooting](https://img.shields.io/badge/TROUBLESHOOTING-B91C1C?style=for-the-badge)](트러블슈팅)
[![Deployment](https://img.shields.io/badge/DEPLOYMENT-1A1A1A?style=for-the-badge)](배포)

</div>

<br>

## 어디부터 볼까요

| 이런 분께 | 이 문서부터 |
|:--|:--|
| 서비스가 어떻게 생겼는지 보고 싶다 | [화면](화면) |
| 일단 실행해보고 싶다 | [로컬 개발 환경](로컬-개발-환경) |
| 구조가 궁금하다 | [아키텍처](아키텍처) → [도메인 모델](도메인-모델) |
| 어려웠던 부분이 궁금하다 | [핵심 구현](핵심-구현) → [트러블슈팅](트러블슈팅) |
| API를 써보고 싶다 | [API](API) |

> [!TIP]
> 이 프로젝트에서 가장 읽을 만한 문서는 [트러블슈팅](트러블슈팅)입니다.
> 실시간 좌석 갱신이 에러 없이 죽어 있던 이유, 요청 본문의 회원 ID를 믿다가 생긴 구멍처럼
> 실제로 겪은 문제 7건을 증상부터 해결까지 적어뒀습니다.

## 프로젝트 한눈에

| 항목 | 내용 |
|:--|:--|
| 기간 | 2026.01 - 2026.03 |
| 인원 | 3명 |
| 저장소 | [SO0omin/KINO](https://github.com/SO0omin/KINO) |
| 통합 브랜치 | `dev` |

**Backend** &nbsp; Java 17 · Spring Boot 4 · JPA · MySQL · Spring Security + JWT · WebSocket STOMP

**Frontend** &nbsp; React 19 · TypeScript · Vite · Tailwind CSS · shadcn/ui

**Infra** &nbsp; Docker · GitHub Actions · AWS EC2 / RDS

**External API** &nbsp; 토스페이먼츠 · 카카오·네이버·구글 OAuth2 · Solapi SMS · Gmail SMTP

## 담당

세 명이 도메인을 나눠 맡고, 경계가 닿는 화면은 함께 만들었습니다.

| 담당 | 영역 |
|:--|:--|
| **정수민** | 좌석 지정 예매 · 실시간 좌석 동기화 · 회원·비회원 인증 · 소셜 로그인 · 극장·상영시간표 |
| **함한솔** | 결제 및 PG 연동 · 쿠폰·포인트 · 마이페이지 전 섹션 · 예매 내역 및 취소 |
| **이류진** | 예매 필터 · 영화 목록·상세 · 리뷰 · 메인 페이지 · 박스오피스 랭킹 |

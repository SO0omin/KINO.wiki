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

## 기술 스택

**Backend**

![Java](https://img.shields.io/badge/Java_17-1A1A1A?style=flat-square&logo=openjdk&logoColor=B91C1C)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_4-1A1A1A?style=flat-square&logo=springboot&logoColor=B91C1C)
![JPA](https://img.shields.io/badge/JPA_·_Hibernate-1A1A1A?style=flat-square&logo=hibernate&logoColor=B91C1C)
![MySQL](https://img.shields.io/badge/MySQL_8-1A1A1A?style=flat-square&logo=mysql&logoColor=B91C1C)
![Spring Security](https://img.shields.io/badge/Spring_Security-1A1A1A?style=flat-square&logo=springsecurity&logoColor=B91C1C)
![JWT](https://img.shields.io/badge/JWT-1A1A1A?style=flat-square&logo=jsonwebtokens&logoColor=B91C1C)
![STOMP](https://img.shields.io/badge/WebSocket_STOMP-1A1A1A?style=flat-square&logo=socketdotio&logoColor=B91C1C)

**Frontend**

![React](https://img.shields.io/badge/React_19-1A1A1A?style=flat-square&logo=react&logoColor=B91C1C)
![TypeScript](https://img.shields.io/badge/TypeScript-1A1A1A?style=flat-square&logo=typescript&logoColor=B91C1C)
![Vite](https://img.shields.io/badge/Vite_7-1A1A1A?style=flat-square&logo=vite&logoColor=B91C1C)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS_4-1A1A1A?style=flat-square&logo=tailwindcss&logoColor=B91C1C)
![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-1A1A1A?style=flat-square&logo=shadcnui&logoColor=B91C1C)

**Infra**

![Docker](https://img.shields.io/badge/Docker-1A1A1A?style=flat-square&logo=docker&logoColor=B91C1C)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-1A1A1A?style=flat-square&logo=githubactions&logoColor=B91C1C)
![AWS](https://img.shields.io/badge/AWS_EC2_·_RDS-1A1A1A?style=flat-square)

**External API**

![TossPayments](https://img.shields.io/badge/토스페이먼츠-1A1A1A?style=flat-square)
![Kakao](https://img.shields.io/badge/Kakao_OAuth-1A1A1A?style=flat-square&logo=kakao&logoColor=B91C1C)
![Naver](https://img.shields.io/badge/Naver_OAuth-1A1A1A?style=flat-square&logo=naver&logoColor=B91C1C)
![Google](https://img.shields.io/badge/Google_OAuth-1A1A1A?style=flat-square&logo=google&logoColor=B91C1C)
![Solapi](https://img.shields.io/badge/Solapi_SMS-1A1A1A?style=flat-square)
![SMTP](https://img.shields.io/badge/Gmail_SMTP-1A1A1A?style=flat-square&logo=gmail&logoColor=B91C1C)

## 담당

세 명이 도메인을 나눠 맡고, 경계가 닿는 화면은 함께 만들었습니다.

| 담당 | 영역 |
|:--|:--|
| **정수민** [![SO0omin](https://img.shields.io/badge/@SO0omin-1A1A1A?style=flat-square&logo=github&logoColor=white)](https://github.com/SO0omin) | 좌석 지정 예매 · 실시간 좌석 동기화 · 회원·비회원 인증 · 소셜 로그인 · 극장·상영시간표 |
| **함한솔** [![h-ns-l0](https://img.shields.io/badge/@h--ns--l0-1A1A1A?style=flat-square&logo=github&logoColor=white)](https://github.com/h-ns-l0) | 결제 및 PG 연동 · 쿠폰·포인트 · 마이페이지 전 섹션 · 예매 내역 및 취소 |
| **이류진** [![ryurujxx](https://img.shields.io/badge/@ryurujxx-1A1A1A?style=flat-square&logo=github&logoColor=white)](https://github.com/ryurujxx) | 예매 필터 · 영화 목록·상세 · 리뷰 · 메인 페이지 · 박스오피스 랭킹 |

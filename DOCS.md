# 📜 Frontend Development Guidelines

이 문서는 `ANTIGRAVITY.md`를 바탕으로 프론트엔드 애플리케이션(`apps/web`)의 책임, 기술 스택 및 준수 규칙을 정의합니다.

## 1. Project Overview (프로젝트 개요)
- **Name:** 네이버 지도 맛집 서비스 (Frontend)
- **Role:** 사용자 인터페이스 및 지도 서비스 제공자
- **Goal:** 사용자의 현재 위치를 기반으로 음식점 정보를 제공하고, 사용자 리뷰 기능을 지원하며, 네이버 지도 API 호출을 최적화함.

## 2. Technical Stack (기술 스택)
- **Framework:** Next.js (App Router) - 최신 App Router 구조 사용
- **Language:** TypeScript - 엄격한 타입 체크 적용
- **Styling:** Tailwind CSS - 유틸리티 우선 스타일링
- **State Management / Data Fetching:** TanStack Query - 서버 상태 관리 및 캐싱
- **Maps API:** Naver Maps API v3 - 네이버 지도 서비스 연동

## 3. Core Responsibilities (핵심 책임)

### 3.1 Map Interaction (지도 상호작용)
- 사용자의 현재 위치(Geolocation)를 지도에 표시함.
- 지도 위에 음식점 마커(Marker)를 렌더링함.
- 지도의 드래그(Panning), 확대/축소(Zooming) 이벤트를 효율적으로 처리함.

### 3.2 Data Integration (데이터 통합)
- 음식점 데이터 및 리뷰 정보를 위해 백엔드 API(`apps/api`)와 통신함.
- 백엔드에서 정의한 API 명세(Swagger/DTO)를 엄격히 준수하여 통신함.

### 3.3 Review System (리뷰 시스템)
- 리뷰 목록 조회를 위한 UI 구현.
- 새로운 리뷰 추가(평점 선택 + 텍스트 입력)를 위한 UI 구현.

## 4. Coding Guidelines (코딩 가이드라인)
- **Type Safety:** `any` 타입을 절대 사용하지 말 것. 모든 데이터에 대해 명확한 인터페이스(Interface)를 정의할 것.
- **Modularity:** UI를 재사용 가능한 컴포넌트 단위로 분리하여 개발할 것.
- **Environment Variables:**
  - `.env.local` 파일을 통해 관리함.
  - `NAVER_MAP_CLIENT_ID`: 지도 렌더링을 위한 클라이언트 ID (필수).
  - `NAVER_MAP_CLIENT_SECRET`: 필요한 경우 서버 측 인증용으로 사용.
  - `NODE_ENV`: 'dev' | 'prod' | 'stage' 환경 구분.

## 5. Deployment (배포)
- **Docker:** 애플리케이션을 Docker 컨테이너로 빌드할 것.
- **CI/CD:** PR 생성 시 자동 빌드 및 테스트 수행; 메인 브랜치 머지 시 자동 배포 파이프라인 작동.

## 6. Next Steps (향후 작업 단계)
1. **Next.js 프로젝트 초기화:** `apps/web` 폴더 내에 프로젝트 생성.
2. **Tailwind CSS 설정:** 프로젝트 초기 스타일링 환경 구축.
3. **TanStack Query 설정:** 데이터 페칭을 위한 Provider 설정.
4. **네이버 지도 스크립트 로더 구현:** 네이버 지도 API 로드 및 초기화 로직 작성.
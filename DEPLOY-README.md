# 북극성 · Polaris Club — 원클릭 배포 패키지

이 패키지는 북극성 클럽 (Beacon AI) 금융 교육 플랫폼의 완전한 소스 코드입니다.

## 빠른 시작 (One-Click Deploy)

### 1) 압축 해제
```bash
tar -xzf polaris-club-source.tar.gz -C polaris-club
cd polaris-club
```

### 2) 의존성 설치 & 개발 서버 실행
```bash
bun install        # 또는: npm install
bun dev            # 또는: npm run dev
```
브라우저에서 http://localhost:8080 접속

### 3) 프로덕션 빌드
```bash
bun run build
bun run start
```

## 배포 옵션

| 플랫폼 | 명령 / 방법 |
|---|---|
| **Lovable** | 현재 프로젝트의 Publish 버튼 → 즉시 `*.lovable.app` 도메인 배포 |
| **Cloudflare Pages / Workers** | `bun run build` 후 `.output/` 디렉터리 업로드 |
| **Vercel** | `vercel --prod` (TanStack Start 자동 인식) |
| **자체 서버 (Node 20+)** | `bun run build && bun run start` (포트 3000) |

## 기술 스택
- React 19 + TanStack Start v1 (SSR)
- Vite 7 · TailwindCSS v4
- Bun (또는 Node 20+)

## 주요 기능
- 실시간 한국 시장 티커 (KOSPI, KOSDAQ, 삼성전자 외)
- **Beacon AI 실시간 인텔리전스 프리뷰** (시장 심리 게이지 + 라이브 시그널 피드 + 스파크라인)
- 모든 연락 · 가입 CTA → 통합 가입 신청 다이얼로그
- 한국어 UI · Bloomberg + Morningstar 스타일

## 문의
support@vocalbridge.org · https://vocalbridge.space

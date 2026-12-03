# FinMate App

> 20대가 금융을 미루지 않고 **또래 구경 → 오늘의 작은 미션 → AI 그림일기**로 첫 금융 습관을 시작하는 소셜 핀테크 모바일 웹앱

[FinMate API (Spring Boot)](https://github.com/gaga-studio/finmate-api) · [합성 데이터셋 (finmate-data)](https://github.com/gaga-studio/finmate-data) · [포트폴리오 상세](https://sjh9714.vercel.app/projects/finmate) · [팀 발표자료](docs/FinMate-발표자료.pptx)

| 항목 | 내용 |
|---|---|
| 성과 | 하나금융그룹 × 금융감독원 **2026 청년 금융인재** 결선 진출 (팀 가가제작소 · 4인 · 2026.04 ~ 2026.08) |
| 담당 | 기획 · 97명 설문 · 108명 컨셉 테스트(팀 협업) / **프론트엔드 5탭 웹앱 · 커스텀 SVG · API 연동 단독 구현** |
| 기술 | React 19 · TypeScript · Vite · Tailwind CSS v4 · Motion · React Router 7 · 커스텀 SVG · Playwright |

## 5개 탭 사용자 여정

팀의 97명 설문과 108명 홈 화면 컨셉 테스트에서 20대는 복잡한 숫자 표보다 **직관적인 시각 비교와 오늘 당장 끝내는 작은 행동**에 반응했습니다. 그래서 `피드(동기) → 마이(현재 상태) → 미션(오늘 행동) → 기록(회고) → 분석(미래 투영)`으로 이어지는 5탭 모바일 구조를 설계했습니다.

<table>
  <tr>
    <td align="center" width="20%"><img src="docs/assets/screens/demo-mobile.png" alt="FinMate 마이 모바일 화면" width="160" /><br/><sub><b>1. 마이</b><br/>물잔 예산 · 저축 · 투자</sub></td>
    <td align="center" width="20%"><img src="docs/assets/screens/feed-mobile.png" alt="FinMate 피드 모바일 화면" width="160" /><br/><sub><b>2. 피드</b><br/>또래 비교 · 그룹 탐색</sub></td>
    <td align="center" width="20%"><img src="docs/assets/screens/missions-mobile.png" alt="FinMate 미션 모바일 화면" width="160" /><br/><sub><b>3. 미션</b><br/>예산 챌린지 · 포인트</sub></td>
    <td align="center" width="20%"><img src="docs/assets/screens/diary-mobile.png" alt="FinMate 기록 모바일 화면" width="160" /><br/><sub><b>4. 기록</b><br/>AI 그림일기 · 9:16 카드</sub></td>
    <td align="center" width="20%"><img src="docs/assets/screens/insights-mobile.png" alt="FinMate 분석 모바일 화면" width="160" /><br/><sub><b>5. 분석</b><br/>6개월 투영 · AI 코치</sub></td>
  </tr>
</table>

<table>
  <thead>
    <tr>
      <th width="13%">화면 탭</th>
      <th width="45%">사용자 경험</th>
      <th width="42%">데이터 원천 · 핵심 구현</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>1. 마이</b></td>
      <td>물잔 예산 게이지 · 저축 링 · 투자 라인을 좌우/상하 2축으로 넘기며 일 · 주 · 월 확인</td>
      <td><code>selectors.ts</code> 원장 파생 · 차트 라이브러리 없이 SVG + Motion 직접 구현</td>
    </tr>
    <tr>
      <td><b>2. 피드</b></td>
      <td>소득 · 소비 · 지역이 비슷한 또래 그룹 탐색 및 금융 스토리 카드</td>
      <td>실제 금액 대신 구간 비교 · 서버 모드에서 월별 소득대 평균 API 연동</td>
    </tr>
    <tr>
      <td><b>3. 미션</b></td>
      <td>예산 챌린지 · 금융 퀴즈 참여 및 포인트 리워드 확인</td>
      <td>거래 원장에서 달성 여부 직접 파생</td>
    </tr>
    <tr>
      <td><b>4. 기록</b></td>
      <td>하루 소비를 6종 화풍 AI 그림일기로 남기고 9:16 Wrapped 카드 저장</td>
      <td><code>html-to-image</code> 카드 내보내기 · 서버 모드 월별 요약 · 날짜별 거래 연동</td>
    </tr>
    <tr>
      <td><b>5. 분석</b></td>
      <td>최근 3개월 습관 기반 6개월 투영 그래프 · 또래 기준선 비교 · AI 코치 시연</td>
      <td>근거 있는 선형 투영 SVG + 시연 코치 대화 흐름</td>
    </tr>
  </tbody>
</table>

## 프론트엔드 데이터 흐름

발표 · 시연용 고정 목 데이터와 실제 `finmate-api` 원장 응답을 별도 화면으로 나누지 않고, `src/data/source.tsx` 경계 하나에서 전환하도록 설계했습니다.

```mermaid
flowchart LR
  Env["VITE_API_URL 유무"] --> Source["src/data/source.tsx<br/>단일 데이터 공급 경계"]
  Source -->|미설정: 발표 · 시연| Mock["고정 목 데이터<br/>재현 가능한 데모"]
  Source -->|설정: 실서버 연동| API["finmate-api<br/>원장 · 또래 · 기록 · NO_DATA 노출"]
  Mock --> Selectors["src/data/selectors.ts<br/>원장 순수 셀렉터"]
  API --> Selectors
  Selectors --> UI["5개 탭 · 커스텀 SVG<br/>차트 라이브러리 의존성 0개"]
```

## 주요 설계 결정과 트레이드오프

### 1. 시연 모드와 실서버 원장을 같은 UI 경계(`source.tsx`)에서 전환

- **배경**: 발표 · 촬영에는 재현 가능한 고정 데이터가 필요하지만, 서버 연동 시 별도 화면을 복제하면 UI가 둘로 갈라집니다. 반대로 서버 오류나 미적재 기간(`NO_DATA`)을 조용히 시연 금액으로 덮어쓰면 사용자가 가짜 잔액을 실제 데이터로 오해합니다.
- **설계**: `VITE_API_URL` 유무로 데이터 공급자만 바꾸고, 서버 모드에서 연결된 영역(마이 예산 · 소비 TOP 5, 피드 더보기 또래 평균, 기록 월별 요약 · 날짜별 거래)은 5xx 오류나 `NO_DATA`를 시연 금액으로 숨기지 않고 상태 그대로 노출합니다.
- **제약**: 시연 콘텐츠 성격이 강한 피드 스토리 카드 · AI 코치 대화는 서버 모드에서도 기존 시연 공급 경로를 유지해 데모 완성도를 지켰습니다.

### 2. 차트 라이브러리 의존성 0개: 원장 순수 셀렉터 + 커스텀 SVG

- **배경**: 범용 차트 라이브러리는 사인파로 출렁이는 물잔 예산 게이지나 2축 캐러셀 전환 같은 모바일 인터랙션을 맞추기 어렵고 번들 크기만 키웁니다.
- **설계**: 모든 화면 수치를 `src/data/selectors.ts`의 거래 원장 순수 셀렉터로 통일하고, 물잔 · 저축 링 · 투영 라인을 커스텀 SVG + Motion으로 직접 그렸습니다.

<details>
<summary>E2E 경계 검증 시나리오 요약 (Playwright)</summary>

- [`e2e/original-ui.spec.ts`](e2e/original-ui.spec.ts): 5개 탭 기본 시연, 일 · 주 · 월 전환, 소비 · 저축 · 투자 카드, 9:16 공유 카드 흐름 검증
- [`e2e/spending.spec.ts`](e2e/spending.spec.ts): 실서버 API 금액 전환, 503 오류 주입 시 시연 금액 폴백 금지, 미적재 날짜 조회 시 `NO_DATA` 표기 고정

</details>

## 코드 읽기 지도 (Start Here)

| 관심 주제 | 핵심 파일 | 확인할 내용 |
|---|---|---|
| 데이터 경계 (목 ↔ 서버) | [`src/data/source.tsx`](src/data/source.tsx) · [`src/data/use-api-resource.ts`](src/data/use-api-resource.ts) | `VITE_API_URL` 분기 및 오류 · `NO_DATA` 상태 격리 |
| 원장 파생 순수 셀렉터 | [`src/data/selectors.ts`](src/data/selectors.ts) · [`src/data/insights.ts`](src/data/insights.ts) | 일 · 주 · 월 집계 및 6개월 습관 투영 계산 |
| API 클라이언트 계약 | [`src/api/client.ts`](src/api/client.ts) | `finmate-api` 엔드포인트 호출 및 응답 타입 매핑 |
| 5탭 라우터 · 레이아웃 | [`src/app/router.tsx`](src/app/router.tsx) · [`src/app/layouts/TabLayout.tsx`](src/app/layouts/TabLayout.tsx) | 모바일 390×844 프레임 및 5탭 네비게이션 |
| 핵심 화면 | [`src/features/feed/PeerComparisonSheet.tsx`](src/features/feed/PeerComparisonSheet.tsx) · [`src/features/diary/DiaryPage.tsx`](src/features/diary/DiaryPage.tsx) | 또래 비교 시트 · 그림일기 갤러리 구현 |

## 실행 방법

```bash
# 1. 고정 시연 모드 (http://localhost:5175)
npm ci
npm run dev -- --host 127.0.0.1 --port 5175

# 2. finmate-api(:18081) 연동 서버 모드
VITE_API_URL=http://localhost:5175 npm run dev -- --host 127.0.0.1 --port 5175
```

## 한계 및 문서

- 실제 은행 계좌나 실사용자의 금융 정보를 연동하지 않으며, 기본 실행은 고정 합성 데이터 시연 모드입니다.
- 온보딩 설문(97명) · 화면 컨셉 조사(108명)와 데이터 EDA는 팀 협업 영역이며, 시연 앱이 실제 장기 재방문율을 입증한 것은 아닙니다.
- **상세 문서**: [시연 흐름](docs/시연-플로우.md) · [디자인 가이드](docs/design-guide.md) · [개발 · 실행 구조](docs/SERVICE_GUIDE.md) · [검증 기록](docs/VERIFICATION.md) · [이미지 출처](docs/assets/README.md)

# FinMate

> 금융이 막막한 20대의 첫 금융 온보딩 모바일 웹앱

FinMate는 또래의 금융 생활을 구경하고, 내 소비를 돌아보고, 오늘 할 수 있는 작은 미션으로 이어지는 모바일 웹 서비스입니다. 하나금융그룹 × 금융감독원 **2026 청년 금융인재** 결선 진출작(가가제작소 4인 팀)이며, 이 저장소는 프론트엔드 모바일 웹앱입니다.

[FinMate API](https://github.com/gaga-studio/finmate-api) · [데이터 프로젝트](https://github.com/gaga-studio/finmate-data) · [포트폴리오 상세](https://sjh9714.vercel.app/projects/finmate) · [팀 발표자료](docs/FinMate-발표자료.pptx)

| 설계 과제 | 한 일 | 결과 |
|---|---|---|
| [시연 데이터와 실제 서버 원장을 같은 화면으로 다룬다](#1-시연-데이터와-실제-서버-원장을-같은-화면으로-다룬다) | `src/data/source.tsx` 데이터 경계 분리 · 서버 오류와 `NO_DATA`를 시연 금액으로 숨기지 않음 | 마이 · 피드 더보기 · 기록 탭에서 실제 API 원장 전환 및 오류 · 미적재 상태 분리 검증 |
| [외부 차트 라이브러리 없이 모바일 5탭 금융 지표를 구현한다](#2-외부-차트-라이브러리-없이-모바일-5탭-금융-지표를-구현한다) | 원장 파생 순수 셀렉터 통일 · 커스텀 SVG + Motion(물잔 · 링 · 라인) · 9:16 Wrapped 이미지 저장 | 차트 라이브러리 의존성 0개 · 일간/주간/월간 전환 및 공유 카드 흐름 구현 |

## 1. 시연 데이터와 실제 서버 원장을 같은 화면으로 다룬다

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture/story-data-source-dark.svg"><img src="docs/assets/architecture/story-data-source-light.svg" alt="고정 시연 데이터와 실제 백엔드 API 원장을 같은 화면에서 전환하는 데이터 경계" width="880"/></picture>

**문제**

- 해커톤 발표 · 촬영에는 재현 가능한 고정 시연 데이터가 필요하지만, 백엔드 원장과 연결할 때 별도 화면을 만들면 유지보수가 갈라집니다.
- 서버 연동 영역에서 API 오류나 미적재 기간(`NO_DATA`)을 조용히 시연 금액으로 덮어쓰면, 사용자가 잘못된 잔액 · 지출을 실제 데이터로 오해합니다.

**해결**

- `src/data/source.tsx`에 데이터 경계를 두고 `VITE_API_URL` 유무로 고정 시연 모드와 서버 모드를 같은 UI 위에서 전환합니다.
- 서버 모드에서 연결된 영역(마이 예산 카드 · 소비 탑 5, 피드 더보기 월별 또래 평균, 기록 탭 월별 요약 · 날짜별 거래)은 5xx 오류나 `NO_DATA`를 시연 금액으로 숨기지 않고 상태 그대로 보여 줍니다.

**결과**

- Playwright E2E(`e2e/original-ui.spec.ts`, `e2e/spending.spec.ts`)로 5탭 기본 시연, 실제 API 금액 전환, 503 오류 표시, 미적재 날짜 `NO_DATA` 처리를 고정했습니다.

## 2. 외부 차트 라이브러리 없이 모바일 5탭 금융 지표를 구현한다

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture/story-ui-flow-dark.svg"><img src="docs/assets/architecture/story-ui-flow-light.svg" alt="또래 탐색에서 소비 회고와 작은 미션 실행으로 이어지는 FinMate 5탭 흐름" width="880"/></picture>

**문제**

- 팀의 97명 설문과 108명 화면 조사에서 20대는 복잡한 숫자 표보다 직관적인 시각 비교와 오늘 당장 할 수 있는 작은 행동에 반응했습니다.
- 범용 차트 라이브러리는 물잔 수위 게이지나 2축 캐러셀 전환 같은 모바일 인터랙션을 맞추기 어렵고 번들 크기만 커집니다.

**해결**

- 화면의 모든 지표를 거래 원장에서 파생하는 순수 셀렉터(`src/data/selectors.ts`)로 통일했습니다.
- 물잔 예산 게이지(사인파 루프), 저축 링, 투자 라인 그래프를 외부 차트 라이브러리 없이 커스텀 SVG와 Motion으로 직접 구현하고, 아트 카드를 9:16 Wrapped 이미지로 저장 · 공유할 수 있게 연결했습니다.

**결과**

- 차트 라이브러리 의존성 0개로 모바일 5탭(마이 · 피드 · 분석 · 미션 · 기록)과 일간 · 주간 · 월간 기간 전환, 공유 카드 저장 흐름을 구현했습니다.

## 서비스 화면

![FinMate의 마이 화면과 다섯 탭](docs/assets/screens/demo-desktop.png)

| 화면 | 할 수 있는 일 |
|---|---|
| **마이** | 물잔으로 예산, 게이지로 저축 목표, 그래프로 투자를 확인하고 일간 · 주간 · 월간을 전환합니다. |
| **피드** | 소득 · 소비 · 지역이 비슷한 또래 그룹과 금융 스토리를 살펴보고 메이트와 비교합니다. |
| **분석** | AI 코치 시연 대화에서 소비 고민을 입력하고 저축 계획 · 미래 자산 시뮬레이션을 체험합니다. |
| **미션** | 예산 지키기와 금융 퀴즈 등 작은 미션을 수행하고 포인트 · 챌린지 기록을 확인합니다. |
| **기록** | 하루의 소비를 그림일기와 일별 수입 · 지출 기록으로 돌아보고 9:16 Wrapped 카드를 저장합니다. |

<details>
<summary>모바일 화면 더 보기</summary>

<img src="docs/assets/screens/demo-mobile.png" alt="FinMate 마이 모바일 화면" width="260" />
<img src="docs/assets/screens/feed-mobile.png" alt="FinMate 또래 피드 화면" width="260" />
<img src="docs/assets/screens/insights-mobile.png" alt="FinMate 분석과 AI 코치 시연 화면" width="260" />
<img src="docs/assets/screens/missions-mobile.png" alt="FinMate 미션 화면" width="260" />
<img src="docs/assets/screens/diary-mobile.png" alt="FinMate 소비 기록 화면" width="260" />

</details>

## 실행 방법

```bash
npm ci
npm run dev -- --host 127.0.0.1 --port 5175
```

`http://localhost:5175`에서 고정 시연 모드로 열립니다. [FinMate API](https://github.com/gaga-studio/finmate-api) 데모 서버(`:18081`)를 함께 띄운 뒤 아래 명령을 쓰면 마이 · 피드 더보기 · 기록 탭이 실제 합성 원장에 연결됩니다.

```bash
VITE_API_URL=http://localhost:5175 npm run dev -- --host 127.0.0.1 --port 5175
```

## 한계

- 실제 은행 계좌나 실사용자의 금융 정보를 연동하지 않으며, 기본 실행은 고정 합성 데이터 시연 모드입니다.
- 서버 모드에서도 피드 스토리 · 그룹 카드, 분석 · AI 코치, 미션 · 저축 · 투자 화면은 팀 시연 콘텐츠를 사용합니다.
- 온보딩 설문 · 리서치(97명 설문 · 108명 화면 조사)와 데이터 EDA는 팀원의 작업이며, 이 앱 시연이 실제 재방문 효과를 입증한 것은 아닙니다.

## 사용 기술

React 19 · TypeScript · Vite · Tailwind CSS v4 · Motion · React Router 7 · 커스텀 SVG · html-to-image · Playwright

## 문서

- [시연 흐름](docs/시연-플로우.md) · [화면 디자인 가이드](docs/design-guide.md) · [개발 · 실행 구조](docs/SERVICE_GUIDE.md) · [검증 기록](docs/VERIFICATION.md) · [이미지 출처](docs/assets/README.md)
- [FinMate API](https://github.com/gaga-studio/finmate-api) · [데이터 프로젝트](https://github.com/gaga-studio/finmate-data)

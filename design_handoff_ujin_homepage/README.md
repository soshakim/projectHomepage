# Handoff: 유진기술 (UJIN Technology) 회사 소개 홈페이지

## Overview
유진기술 회사 소개용 원페이지 홈페이지 디자인입니다. 회사 IR 자료(`유진기술_IR_홈페이지용.pdf`)를 바탕으로 구성했습니다. 소개하는 내용은 발전기 고정자 웨지 검사 로봇(두께 18mm, 1.5kg, 20mm 에어갭 진입), AI(GMM) 판정, 디지털 웨지맵, 현장 실증 결과, 시장 규모, 팀입니다. 페이지는 세로로 긴 한 장이며 15개 섹션과 고정 헤더, 푸터로 이루어져 있습니다.

- 공식 연락처: **kimyg@ujintech.net** (헤더 CTA, 문의 섹션, 푸터 세 곳에 있습니다)
- 회사 주소: **대전광역시 유성구 유성대로 1646, 이노비즈파크 412호 (한남대학교 대덕밸리 캠퍼스)** (문의 섹션, 푸터)
- 전화번호·대표이사 사진은 **의도적으로 게시하지 않습니다** (클라이언트 결정).
- 언어: 한국어 위주이고, 마이크로 라벨만 영문 대문자를 씁니다.

## About the Design Files
이 폴더의 파일은 **HTML로 만든 디자인 레퍼런스**입니다. 의도한 모양과 동작을 보여주는 프로토타입이며, 그대로 배포하는 프로덕션 코드가 아닙니다. 대상 코드베이스의 기존 환경(React/Next.js, Vue, Astro 등)과 그 패턴으로 **다시 구현**해 주세요. 기존 환경이 없다면 정적 마케팅 사이트에 맞는 프레임워크를 고르면 됩니다. 추천은 Next.js(SSG) 또는 Astro입니다. 다만 HTML 자체는 정적이고 의존성이 없어서, 그대로 호스팅해도 동작합니다.

## Fidelity
**High-fidelity.** 색상, 타이포그래피, 간격, 인터랙션이 모두 최종값입니다. 아래 수치를 그대로 재현해 주세요. 정확한 값은 `site.css`(레이아웃/컴포넌트)와 `colors_and_type.css`(디자인 토큰)에 있습니다.

---

## Global Layout
- 컨테이너 `.wrap`: `max-width: 1200px; margin: 0 auto; padding: 0 40px` (720px 이하에서는 `0 20px`)
- 섹션 `section.s`: `padding: 128px 0` (720px 이하에서는 `88px 0`)
- 섹션 배경은 세 가지를 번갈아 씁니다.
  - 기본: `--bg #F5F1EA`
  - `.inset`: `--bg-inset #EDE7DC`
  - `.dark`: `--ink-900 #0D1620`, 텍스트 `--fg-inv #FBF9F4`
- 섹션 헤더 패턴 `.head` (아래 여백 64px):
  - kicker: 12px / 600 / letter-spacing 0.14em / 대문자 / `--brand-600 #467A69`. 앞에 mono 번호를 `--fg3`로 붙입니다.
  - h2: `clamp(30px, 3.4vw, 46px)` / 700 / line-height 1.18 / letter-spacing -0.025em / max-width 880px. 강조는 `<em>`로 하며 기울이지 않고 색만 `--brand-600`으로 바꿉니다(다크 섹션에서는 `--brand-300 #8FBBA9`).
  - sub: 18px / `--fg2 #55697F` / max-width 760px / margin-top 18px
  - `.head.split`: 좌측 제목과 우측 statpill을 flex `space-between`, `align-items: flex-end`로 배치합니다.
- 카드 `.card`: bg `--bg-elev #FBF9F4`, `border: 1px solid --line-soft #E7E0D2`, radius 8px, shadow `--sh-1`, hover 시 `--sh-2` (180ms ease-out). 카드에 컬러 상단 보더나 좌측 레일은 쓰지 않습니다.
- 숫자: `.num` = Space Grotesk, tabular-nums, letter-spacing -0.02em. 라벨과 코드에는 `.mono` = JetBrains Mono를 씁니다.

## Header (fixed)
- 높이 72px, `position: fixed; z-index: 50`
- 기본 상태(히어로 위): 배경 투명, 흰색 로고(`logo_white.png`, 높이 34px), 메뉴 링크는 14px / 500 / `rgba(251,249,244,.78)`이고 hover나 활성 상태에서 `#fff`
- `.solid` 상태(`scrollY > innerHeight × 0.75`일 때):
  - 배경 `rgba(245,241,234,.97)`, 하단 `box-shadow: 0 1px 0 --line-soft`
  - 컬러 로고 `logo.png`로 바뀝니다.
  - 링크는 `--fg2`, 활성 링크는 `--fg1`
  - 전환은 280ms ease-out
- 메뉴(좌→우, 오른쪽 정렬, gap 28px): 왜 발전기인가(#why) · 현장의 문제(#problem) · 솔루션(#solution) · 실증(#proof) · 시장(#market) · 팀(#team)
- CTA "문의하기"(#contact): 14px / 600, padding 9×18, radius 8px, bg `--brand-400 #7BAE9F`, 텍스트 `--ink-900`. hover 시 `--brand-500 #5E9683` + 흰 글자, active 시 `scale(.98)`
- 1080px 이하: 메뉴 숨김 → 44×44 햄버거 버튼(`#menuBtn`) 노출. 720px 이하에서는 헤더 CTA도 숨기고 햄버거만 남깁니다.
- 모바일 메뉴 `.mnav`: 헤더 아래(top 72px) 전폭 드롭다운, bg `--bg`, `--sh-3`. 항목 높이 52px / 17px / 600, 우측 mono 번호(01–06), 하단 Primary "문의하기". 열림 시 opacity 0→1 + translateY(-8px→0), 280ms ease-out. 헤더는 `.open` 상태로 크림 배경 + 컬러 로고 전환, 햄버거 아이콘은 X로 모핑, `body` 스크롤 잠금.

## Sections

### 01 Hero (`#top`)
- `min-height: 100svh`, 텍스트 색 `--fg-inv`
- 배경 `hero_clean.jpg` (cover, `center 60%`). 진입 애니메이션으로 `scale(1.04)→1`을 2.4s ease-out 동안 줍니다.
- 스크림: `linear-gradient(90deg, rgba(13,22,32,.72) 0%, rgba(13,22,32,.25) 55%, transparent 80%)` 위에 `linear-gradient(180deg, transparent 55%, rgba(13,22,32,.7) 100%)`를 겹칩니다.
- eyebrow: "UJIN TECHNOLOGY · 발전기 검사 자동화", 13px / 600 / 0.14em / `--accent-500 #F5C842`
- H1: "발전기를 읽다,<br>**정비의 미래**를 열다" (강조 부분은 `--brand-300`). `clamp(44px, 6.2vw, 88px)` / 700 / lh 1.08 / ls -0.03em
- lede: `clamp(16px, 1.5vw, 20px)` / `rgba(251,249,244,.82)` / max-width 640px. 문구는 "**20mm Air-Gap 로봇 검사** · **AI 진단** · **Intelligent O&M**" 줄바꿈 후 "회전자를 빼지 않고 고정자 내부로 진입해, 웨지 체결강도를 데이터로 판정합니다."
- 버튼(gap 12px, margin-top 40px)
  - Primary "솔루션 보기 →"(#solution): 15px / 600, padding 14×24, radius 8px, brand-400
  - Ghost "도입 문의"(#contact): `1px solid rgba(251,249,244,.35)`, hover 시 보더 `#fff`, bg `rgba(251,249,244,.08)`
- 하단 스트립 `.hero-strip`: 상단 보더 `rgba(251,249,244,.18)`, 4열 그리드, 열 사이 보더 `rgba(251,249,244,.12)`
  - 각 셀: mono 11px 라벨 → 26px / 600 숫자 → 14px 설명
  - 내용: `01 · MARKET 2.04조 국내 발전정비 시장` / `02 · ACCESS 20mm 에어갭 진입` / `03 · FIELD 7회 실증` / `04 · 2031 228억 매출 목표`

### 02 Why (`#why`, bg 기본)
- 헤더(split)
  - 제목 "전기가 멈추는 순간,<br>현대사회도 멈춥니다"
  - sub "정전이라는 재앙을 막으려면, 발전기의 이상을 고장 전에 진단해야 합니다."
  - statpill: "2025년 전기 단일 제품 매출 / **93조** / 국내 5위". 32px 숫자, bg-elev, 보더 `--line`
- 체인 그리드: `1fr 56px 1.3fr 56px 1fr`
  - 좌측 카드 "발전원": 수력 / 원자력 / 복합화력
  - 화살표 SVG (`--ink-300`)
  - 중앙 다크 카드: `generator.jpg`(4:3) + "발전기가 멈추면 전력 공급도 멈춘다" + "모든 발전원은 결국 발전기를 거쳐 전기가 됩니다."
  - 화살표 SVG
  - 우측 카드 "전력 수요처": 가정 / 산업·제조 / 데이터센터·AI / 의료·공공
  - 리스트 아이템: bg `--bg`, 보더 line-soft, radius 4px, padding 12×14
- 4단계 스트립 `.steps4`: 1px 간격 그리드에 `--line` 배경
  - 01 전기 · 필수 인프라
  - 02 발전기 정지 · 공급 중단
  - 03 정기검사 · 예방정비 필수
  - 04 크고 지속적인 시장 (하이라이트 bg `--brand-50 #EEF5F2`)

### 03 Loss (`#loss`, inset)
- 헤더(split)
  - 제목 "검사 한 번을 놓치면<br>수백억이 사라집니다"
  - statpill "한국전력 발전자회사 5사 연평균 불시정지 횟수 / 56.4회"
- 공식 카드(가운데 정렬 flex-wrap): `설비 용량 (MW) × 발전 중단 시간 (h) × SMP 단가 (원/kWh) = 발전 중단 기회비용`. 결과 칩은 bg `--oxide-100 #F1D9D3`, 텍스트 `--oxide-700 #822E22`입니다.
- 사례 카드 2열(gap 24px, 사진 높이 220px, 사진 좌상단에 mono 배지 "CASE 01/02")
  - 한울원전 5호기: **593억 원**(56px / 600 / `--oxide-500 #B44A3A`), "A급 검사 미비 → 절연 손상", "원자로 냉각펌프 정지 · 발전 중단 16일" (`plant_hanul.jpg`)
  - 영광원전 5호기: **260억 원**, "계절성 과부하 → 전원장치 고장", "핵연료 제어봉 전원 공급 장치 · 발전 중단 7일" (`plant_yeonggwang.jpg`)
- callout(가운데 정렬, `clamp(20px, 2vw, 26px)` / 600): "검사 정확도를 *데이터로 담보*하는 것이 곧 수백억 규모의 리스크 관리입니다"
- 각주(12px, `--fg3`): 출처 김규환 국회의원실 + 주석 1)~4)

### 04 Mechanism (`#problem`, 기본)
- kicker "01 The Opportunity"
- 제목 "진동과 열이 웨지를 풀고, 풀린 웨지가 *절연을 무너뜨립니다*"
- 3열 카드. 이미지 16:10, 다크 배경
  1. WHERE 발전기 내부 구조 (`gen_cutaway.jpg`)
  2. ZOOM IN 고정자 슬롯 속 웨지 (`wedge_slot.jpg`)
  3. RESULT 웨지가 풀리면 생기는 일 (`insulation_wear.jpg`와 `insulation_break.jpg`를 2분할)
- 고장 메커니즘 5단계 타임라인 `.flow5`
  - 상단 2px 라인에 10px 점을 둡니다.
  - 마지막 단계 "절연파괴 사고"만 oxide 색입니다.
  - 단계: 전자력·열 → 진동·팽창-수축 → 웨지 체결 약화 → 고정자 절연물 마멸 → 절연파괴 사고
- 배너(bg `--ink-800 #1B2A3A`, radius 8px): "그래서 웨지 체결강도를 *주기적으로 정밀 검사*해…"(강조는 `--accent-500`). 우측에 노란 칩 "경상정비 필수 항목"
- Reference 각주(EPRI 2020)

### 05 Limits (inset)
- 제목 "현재 정비 방식의 한계"
- 그리드 `1.6fr 1fr`
  - 좌측: 2×2 문제 카드
    - 01 비표준 수작업
    - 02 데이터 축적 부재
    - 03 정비 공기 부담
    - 04 숙련인력 부족
  - 그 아래 "결과" 필 행: 품질 편차 / 장기 정지 부담 / 예측정비 한계 / **불시 정지 시 발전 중단 손실로 직결**(oxide-500 채움, 흰 글자)
  - 우측: 현장 사진 2장(16:9, radius 8px. `manual_inspect1.jpg`, `manual_inspect2.jpg`)과 캡션

### 06 Solution (`#solution`, 기본)
- kicker "02 The Solution"
- 제목 "유진기술은 회전자를 빼지 않고, *데이터로 판정합니다*"
- 그리드 `1.5fr 1fr`
  - 좌측 비교 테이블(행 보더 `--line`, UJIN 열 bg `--brand-50`)

    | | AS-IS | UJIN SOLUTION |
    |---|---|---|
    | 시간 | 회전자 인출 포함 수주 공정 | **회전자 미인출 · 틈새로 로봇 투입** / 웨지 1개당 검사 8.23초 (공인시험) |
    | 비용 | 해외 OEM 고가 기술용역 (3종 2.5억) | **국내 직접 수행** / 기술용역비 50% 이하 절감 목표 |
    | 안전 | 크레인 인출 · 작업자 내부 진입 | **1.5kg 경량 로봇** / 20mm Air-gap 진입 · 3방향 카메라로 내부 확인 |
    | 정확성 | 숙련자 청음 판정 · 수기 기록 | **AI(GMM) 3(5)단계 정량 판정 97.22%** / 디지털 웨지맵 · N차 경향분석 |

  - 우측: 다크 타일 2개(`robot_slim.jpg`, `robot_rotor.jpg`) + 캡션
- 인용(상단 보더, `clamp(22px, 2.4vw, 32px)` / 600): "검사를 매번 사는 용역에서, 발전사가 쌓아가는 *데이터 자산*으로 바꿉니다."

### 07 Platform (dark)
- 제목 "로터 인출 없이 20mm급 에어갭을 주행하는 *3종 올인원 로봇*"
- 3열 박스(보더 `rgba(251,249,244,.12)`, bg `rgba(251,249,244,.03)`)
  - 큰 숫자는 52px / brand-300입니다: 20mm / 3-in-1 / One-Platform(40px)
  - 리스트 앞에는 6px 라인 마커(brand-400)를 붙입니다.
- 파이프라인 4칸: 01 검사 수행 / 02 데이터 축적 / 03 자동 판독 / 04 보고 자동화(마지막 칸만 brand-400 채움)

### 08 Challenges (기본)
- 제목 "20mm 에어갭 안에서 동시에 풀어야 하는 *6가지 기술 난제*"
- 그리드 `380px 1fr`
  - 좌측 사진 2장: `airgap_blue.jpg` "회전자 인입 상태 · 틈새 진입", `robot_coin.jpg` "18mm — 100원 동전보다 낮은 높이 · 수납형 타격기"
  - 우측 3×2 카드. 각 카드는 번호 → 제목 → 문제 설명 → 점선 구분 → 해결책(핵심 수치만 brand-600)

| # | 제목 | 문제 | 해결 |
|---|---|---|---|
| 01 | 극한 공간 | 20mm급 틈, 회전자·고정자 양면 접촉 금지 | 18mm 몸체에 구동·타격·마이크·카메라 3대 |
| 02 | 중력 역행 주행 | 원통 곡면, 12시 방향은 거꾸로 매달려 주행 | 자석휠 흡착, 축 간격 조절로 기종별 대응 |
| 03 | 반작용 속 타격 | 떠 있는 몸체로 같은 힘·같은 위치 타격 | 수납형 캠 타격기, 위치 정밀도 3.31mm |
| 04 | 소음 속 계측 | 발전소 소음 환경, 초소형 센서만 탑재 가능 | 10mm 마이크 근접 배치, 반복 상관도 0.96 |
| 05 | 정답 없는 판정 | 분해 전에는 실제 체결상태를 알 수 없음 | 비지도학습 GMM 상대평가, 정확도 97.22% |
| 06 | 동시 영상검사 | 한 번 진입으로 육안검사까지 수행 | 3방향 카메라, 이물질 위치를 웨지맵에 연계 |

- 하단 다크 배너: "해외에서도 일부 발전기 OEM만 보유한 기술을 국내 기술로 구현"

### 09 Lineup (inset)
- 제목 "4대 필수 검사 + AI Director = *발전기 검사 통합 솔루션*"
- 2열 레이어 카드
  - LAYER 01: 4대 필수검사 도구, 2×2 타일(96×80 썸네일 + 이름 + 설명 + 상태 칩)
    - EL-CID 검사기 — 개발 중(warn)
    - Wedge 타격센서 — 상용화(ok)
    - 검사용 Camera — 상용화(ok)
    - 흡습 검사기 — 개발 예정(plan)
  - LAYER 02: 로봇 플랫폼 라인업
    - Rotor Exit Type: 회전자 인출 후 정밀 검사 · 4DOF 회전형 로봇 암 · 자율주행 모바일 베이스 · 대형 발전기 ≥300MW
    - Rotor In Type: 회전자 미인출 상태 검사 · 슬림 트랙형 주행체 · 20mm급 틈새 진입 · 중소형 발전기
    - 이미지 높이 150px, `object-fit: contain`, 검정 배경
- LAYER 03 AI Director(ink-800 배너, 그리드 `260px 1fr`): 4단계 루프
  1. PERCEIVE 검출: PPE·FME·웨지 실시간 검출
  2. DECIDE 판정: 절차 이탈·작업 단계 자동 판정
  3. COACH 코칭: 음성·시각 코칭
  4. REPORT 보고: DB화·AI 보고서 자동
- 상태 칩: pill 형태, 12px / 600, 6px 점 포함
  - ok: `#E4F1E8` / `#3F8E5C`
  - warn: `#FBEBCF` / `#E29327`
  - plan: `--bg-inset` / `--fg2`

### 10 Proof (`#proof`, dark)
- kicker "2026 Field Validation"
- 제목 "공인시험과 발전소 현장에서 *입증한 성능*"
- KPI 5칸(1px 간격 그리드). 숫자 44px / 600 / 흰색, 단위 22px / ink-300
  - SLIM 18mm (1.5kg · 무게 50%↓)
  - PRECISION 3.31mm (목표 ±15mm · KTL)
  - **ACCURACY 97.22%** (목표 95% · KTL). 이 칸만 brand-400으로 채워 강조합니다.
  - SPEED 12배 (웨지당 8.23초)
  - FIELD DATA 4,499개 (GT·ST 현장 데이터)
- 그리드 `360px 1fr`
  - 좌측: OEM 비교 테이블(유진기술 열은 brand-300)
    - 크기: M사 600×300 / 유진기술 410×210
    - 두께: 20mm / 18mm
    - 무게: 3kg / 1.5kg
    - 웨지당 검사: 102.3초 / 8.23초
  - 우측: 사진 3장(높이 220px)
    - `airgap_view.jpg` 에어갭 내부 로봇 시점
    - `site_seoincheon.jpg` 서인천복합 8호기 회전자 인입 상태 검사
    - `wedgemap.jpg` GT 웨지맵 2,380개 위치
- 하단 박스: "타격 응답 4,499건으로 *GE · EPRI 기준 정비 우선 슬롯*을 자동 식별"(강조는 accent-500) + 세부 문구

### 11 AI (기본)
- 제목 "정확도의 AI 판독, *디지털 웨지맵* 자산화"
- 그리드 `340px 1fr`
  - 좌측 3단계 카드
    - 01 주파수 특징 추출 (FFT / MFCC)
    - 02 GMM 알고리즘 자동 분류 (AI 기술 기반 분류 모듈)
    - 03 웨지맵 데이터 자산화 (Digital Asset)
  - 우측 모니터 프레임: ink-900, padding 14px, radius 12px, `--sh-3`, 안에 `app_screen.jpg`

### 12 Testbed (inset)
- 제목 "국내 유일 발전기 실물 모사형 *테스트베드* 보유"
- 사진 2장(`1.2fr 1fr`, 높이 380px, 하단 그라데이션 캡션)
  - `testbed_container.jpg`
  - `testbed_stator.jpg`
- 3열 카드
  - 보유 인프라
  - 검증 가능 항목
  - 현장 대응성

### 13 Market (`#market`, 기본)
- kicker "03 Market"
- 제목 "큰 시장 안에서, *명확한 진입점*부터 시작합니다"
- 펀넬 4열(`1fr 1fr 1fr 1.1fr`). 숫자 크기를 76 → 62 → 50px로 줄여 단계를 표현하고, 각 열 위에 6px 바(ink-800)를 둡니다.

| 단계 | 바 너비 | 숫자 | 설명 |
|---|---|---|---|
| 국내 발전정비 시장 전체 | 100% | 2.04조 | 한전KPS 매출 9,431억을 시장 비중 46.2%로 환산 |
| 발전정비(송배전 제외) | 93% | 1.91조 | 발전설비 정비로 한정한 실질 서비스 가능 시장 |
| 국내 발전기 진단 전체 | 22% | 1,000억 | 350기 × ASP 5.7억 ÷ 2년 |

  - 진입점 카드(brand-400 채움): **262.5억** 발전기 고정자 3종 검사
- 출처 각주
- 시장 동인 소제목 + 5열 카드
  1. AI·데이터센터 확산
  2. 신규 발전소 공급 제약
  3. 기존 설비 수명연장
  4. 예방정비 중요성 확대
  5. 검사 자동화 수요 증가

### 14 Team (`#team`, inset)
- kicker "04 Team Building"
- 제목 "로보틱스 전공자가 10년간 파고든<br>*발전기 진단* 한 분야"
- sub "유진기술의 로봇은 한 번에 만들어진 제품이 아닙니다. 로봇공학 연구진이 오랜 기간 발전기 진단이라는 한 문제를 붙들고 쌓은 결과입니다."
- **10년 피처 배너 `.decade`** (이 섹션의 핵심 메시지):
  - 배경 ink-900, radius 12px, padding 56×64. 우상단에 brand 동심원 장식이 있습니다(pseudo, 장식용).
  - 그리드 `auto 1fr`, gap 64px
  - 좌측 거대 숫자 "10": Space Grotesk `clamp(140px, 17vw, 240px)` / 600 / ls -0.06em / brand-300. 옆에 "년"(`clamp(36px, 4vw, 56px)` / 700 / 흰색)
  - 우측
    - mono 라벨 "ROBOTICS × GENERATOR DIAGNOSIS"(accent-500)
    - h3 "로보틱스 전공자의<br>발전기 진단 연구"(`clamp(28px, 3vw, 42px)` / 700)
    - 본문 17px ink-300
    - 3개 지표(상단 보더, 세로 구분선): 9명 기업부설연구소 / 4개 전문 분야 / KTL 공인시험 전 항목 초과 달성
  - 1080px 이하에서는 1열로 바꿉니다.
- **조직도 `.org`** (개인 직원 이름은 클라이언트 요청으로 게재하지 않습니다):
  - 카드 컨테이너 안에 세로 트리를 가운데 정렬합니다. 좌상단 라벨은 "ORGANIZATION / 상용화 실행조직"
  - 1단: CEO 박스(ink-800, min-width 320px). 내용은 "CEO / R&D LEAD · 김영근 대표이사 · KAIST 로봇공학 석사 · 연구소장"
  - 2단: "기업부설연구소 9명" pill(brand-50, 보더 brand-200)
  - 3단: 4개 팀 박스(4열)
    - 01 Robotics / Control — 주행·타격 제어
    - 02 AI / Vision — AI 판정·영상 검사
    - 03 Mechanical / Mechatronics — 초박형 기구 설계
    - 04 Electronics / Smart Mfg. — 센서·전장·생산
    - 각 박스는 역할 pill + 전공 분야로 구성합니다.
  - 연결선: 1px `--line`. 세로선은 CEO→연구소, 연구소→가로 버스 순으로 잇고, 가로 버스(첫/끝 팀 중심까지: `left/right: calc((100% - 3×gap) / 8)`, 2열일 때 `calc((100% - gap) / 4)`)에서 각 팀으로 세로선을 내립니다(모두 CSS pseudo-element).
  - 1080px 이하에서는 팀을 2×2로 놓고 아래 행의 연결선을 숨깁니다. 720px 이하에서는 팀을 1열로 놓고 연결선을 모두 숨깁니다.
- Exit 카드 2열
  - 01 IPO
  - 02 Strategic M&A
- 경로 필: 7종 상용화 → 반복수주 → AI/SaaS → 안정적 현금흐름, 우측 정렬 문구 "Exit은 목표가 아니라 사업성과의 결과"

### 15 Contact / Closing (`#contact`)
- 배경 `hero_clean.jpg` (`center 70%`)
- 스크림: `linear-gradient(180deg, rgba(13,22,32,.85), rgba(13,22,32,.4) 45%, rgba(13,22,32,.85))`
- 상단 padding 160px
- H2 "검증된 로봇에서<br>*반복형 O&M*으로." (`clamp(40px, 5vw, 72px)`)
- lede "2.04조 시장 × 20mm 진입 × 7회 실증 · 유상 검사 × M1 → M4 확장"
- 주소 블록 `.addr`(이메일과 버튼 사이, 좌측 1px 구분선 — 720px 이하에서는 상단 구분선): "ADDRESS" 라벨 → 주소 15px 흰색 → "한남대학교 대덕밸리 캠퍼스" 13px ink-300 → "지도 보기 ↗" 링크(13px / 600 / brand-300, 네이버 지도 검색, 새 탭)
- 연락처 박스: bg `rgba(13,22,32,.6)`, 보더 `rgba(251,249,244,.2)`. "CONTACT" 라벨 아래 `kimyg@ujintech.net`(24px / 600, Space Grotesk, mailto 링크), 그 옆에 Primary 버튼 "메일 보내기"(mailto, subject `[유진기술] 문의`)
- 하단에 hero-strip을 다시 배치합니다(margin-top 160px).

### Footer
- bg ink-900, 13px, ink-400
- 흰 로고(26px, opacity .8) · "유진기술 UJIN Technology · 대전광역시 유성구 유성대로 1646, 이노비즈파크 412호 (한남대학교 대덕밸리 캠퍼스) · kimyg@ujintech.net" · "© 2026 UJIN Technology"

---

## Interactions & Behavior
- **앵커 스크롤:** `scroll-behavior: smooth`, `scroll-padding-top: 72px`(헤더 높이)
- **헤더 상태:** 스크롤 위치가 `innerHeight × 0.75`를 넘으면 `.solid` 클래스를 토글합니다(passive scroll listener).
- **활성 메뉴:** IntersectionObserver(`rootMargin: -40% 0px -55% 0px`)로 현재 보이는 섹션의 링크에 `.on`을 붙입니다.
- **스크롤 리빌:** `.rv` 요소는 처음에 `opacity: 0; translateY(16px)`이고, 뷰포트에 들어오면(`rootMargin: 0 0 -8% 0`) `.in` 클래스로 바뀝니다(600ms `cubic-bezier(.2,.7,.2,1)`). 한 번만 실행합니다. `prefers-reduced-motion` 대응도 추가해 주세요.
- **히어로 배경:** scale 1.04→1, 2.4s(로드 시 한 번)
- **버튼:** hover 시 한 단계 어둡게, active 시 `scale(.98)`(120ms). 밝게 만드는 hover는 쓰지 않습니다.
- **포커스:** `a/button:focus-visible` → `2px solid --brand-400`, `outline-offset: 2px` (구현됨)
- **모바일 메뉴:** 버튼 클릭 토글, 메뉴 링크 클릭·`Esc`·뷰포트 1080px 초과 시 닫힘. `aria-expanded` / `aria-label` 동기화.
- **모션 축소:** `prefers-reduced-motion: reduce`에서 리빌·히어로 줌·트랜지션·스무스 스크롤 비활성화 (구현됨)
- 폼, 로딩, 에러 상태는 없습니다. 문의는 mailto 링크만 씁니다.

### Responsive
- **≤1080px:**
  - 헤더 메뉴를 숨깁니다.
  - 다음 2열 레이아웃은 1열로 접습니다: chain(화살표는 90° 회전), limits, compare, six-wrap, proof-grid, ai, tb, layers, director
  - 2열로 바꾸는 요소: six, KPI, funnel, drivers, groups
- **≤720px:**
  - hero-strip은 2×2로 바꿉니다.
  - 그 밖의 다열 그리드는 대부분 1열로 바꿉니다.
  - 연락처 박스는 세로로 쌓습니다.

## State Management
정적 페이지입니다. 클라이언트 상태는 헤더 solid 여부, 활성 섹션 ID, 모바일 메뉴 열림 여부 세 가지뿐이고, 데이터 페칭은 없습니다. 수치를 CMS로 관리하고 싶다면 KPI, 사례, 팀 데이터를 JSON으로 분리하는 것을 권장합니다.

## Design Tokens (`colors_and_type.css`)

**Brand (verdigris)**

| 토큰 | 값 |
|---|---|
| 50 | `#EEF5F2` |
| 100 | `#D6E7E0` |
| 200 | `#B4D2C6` |
| 300 | `#8FBBA9` |
| **400** | **`#7BAE9F`** |
| 500 | `#5E9683` |
| 600 | `#467A69` |
| 700 | `#345D50` |
| 800 | `#23413A` |
| 900 | `#172B26` |

**Accent·Oxide·Ink**

| 그룹 | 값 |
|---|---|
| Accent (safety yellow) | 100 `#FCEFC1` · 300 `#F7D874` · **500 `#F5C842`** · 700 `#C79A22` |
| Oxide (error/loss) | 100 `#F1D9D3` · 300 `#D68878` · **500 `#B44A3A`** · 700 `#822E22` |
| Ink | 900 `#0D1620` · **800 `#1B2A3A`** (본문) · 700 `#2C3E52` · 500 `#55697F` · 400 `#7B8B9E` · 300 `#A8B4C2` |

**Neutrals**

| 토큰 | 값 |
|---|---|
| bg | `#F5F1EA` |
| bg-elev | `#FBF9F4` |
| bg-inset | `#EDE7DC` |
| line | `#D9D1C1` |
| line-soft | `#E7E0D2` |

**Status**

| 상태 | 값 |
|---|---|
| ok | `#3F8E5C` / bg `#E4F1E8` |
| warn | `#E29327` / bg `#FBEBCF` |
| err | oxide-500 / oxide-100 |

**Foreground**

| 토큰 | 값 |
|---|---|
| fg1 | ink-800 |
| fg2 | ink-500 |
| fg3 | ink-400 |
| fg-inv | `#FBF9F4` |

**Typography** (Google Fonts)
- 본문·헤딩: **IBM Plex Sans KR** 300–700
- 숫자·라틴: **Space Grotesk** 400–700
- 모노: **JetBrains Mono** 400–600
- 본문 16px / lh 1.6. `font-feature-settings: 'ss01', 'tnum'`, `text-wrap: pretty`

**Spacing (8px base):** 4 · 8 · 12 · 16 · 24 · 32 · 48 · 64 · 96 · 128

**Radii:** 2 · 4 · **8 (카드·버튼 기본)** · 12 · 16 · pill 999

**Shadows** (차가운 틴트)
- `--sh-1`: `0 1px 0 rgba(23,43,38,.04), 0 1px 2px rgba(23,43,38,.06)`
- `--sh-2`: `0 2px 4px rgba(23,43,38,.05), 0 4px 12px rgba(23,43,38,.08)`
- `--sh-3`: `0 8px 24px rgba(23,43,38,.10), 0 2px 6px rgba(23,43,38,.06)`

**Motion**
- Easing: `--ease-out cubic-bezier(.2,.7,.2,1)`
- Duration: 120 / 180 / 280ms
- 바운스는 쓰지 않습니다.

**금지 사항:** 이모지, 보라 그라데이션, 글래스모피즘, backdrop-blur, 카드 컬러 좌측 레일

## Assets (`assets/img/`)
모든 이미지는 회사 IR PDF에서 추출했습니다. 히어로 이미지는 사용자가 제공한 표지 이미지에서 텍스트를 지운 버전입니다. 대부분 PDF 원본 해상도라 작습니다. **프로덕션에서는 고해상도 원본으로 교체하기를 권장합니다**(특히 hero_clean, re_robot, ri_robot, elcid, camera, humidity, airgap_view).

| 파일 | 용도 |
|---|---|
| `hero_clean.jpg` (2048×1148) | Hero, Closing 배경. 야간 발전소 |
| `logo.png` / `logo_white.png` | UJIN Technology 로고(컬러 #2A5F88 계열 / 흰색) |
| `generator.jpg` | Why 중앙 카드 |
| `plant_hanul.jpg`, `plant_yeonggwang.jpg` | 손실 사례 |
| `gen_cutaway.jpg`, `wedge_slot.jpg`, `insulation_wear.jpg`, `insulation_break.jpg` | 고장 메커니즘 |
| `manual_inspect1.jpg`, `manual_inspect2.jpg` | 현재 정비 현장 |
| `robot_slim.jpg`, `robot_rotor.jpg`, `robot_coin.jpg`, `airgap_blue.jpg` | 로봇 / 에어갭 |
| `elcid.jpg`, `wedge_sensor.jpg`, `camera.jpg`, `humidity.jpg` | 4대 검사 도구 |
| `re_robot.jpg`, `ri_robot.jpg` | RE / RI 라인업 |
| `airgap_view.jpg`, `site_seoincheon.jpg`, `wedgemap.jpg` | 실증 |
| `app_screen.jpg` | AI 진단 앱 화면 |
| `testbed_container.jpg`, `testbed_stator.jpg` | 테스트베드 |

아이콘은 화살표 SVG를 인라인으로만 씁니다(`stroke="currentColor"`, 1.5–2px). 아이콘을 더 쓴다면 Lucide(1.5px stroke)를 사용해 주세요.

## Open Items
- PDF 14페이지의 RE/RI 시연 동영상은 원본 파일이 없어 넣지 않았습니다. 영상이 생기면 섹션 09와 10 사이에 추가하는 것을 권장합니다.
- 사업자등록번호 등 법적 고지 항목이 필요하면 푸터에 추가해 주세요.
- SEO: `<title>`, `meta description`, `theme-color`, OG 태그와 임시 SVG 파비콘("U" 모노그램)이 있습니다. 배포 시 `og:image`를 절대 URL로 바꾸고, 정식 로고 기반 파비콘으로 교체해 주세요.

## Files
- `유진기술 홈페이지.html` — 전체 마크업과 스크롤 스크립트(파일 하단 인라인)
- `site.css` — 레이아웃과 컴포넌트 스타일, 반응형 규칙
- `colors_and_type.css` — 디자인 토큰(CSS 변수)과 Google Fonts import
- `assets/img/*` — 이미지 28종

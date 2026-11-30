# algorithms — 잠정 별값 추정과 공식값 반영

> **[구조개편 2C, 2026-06-16]** 추천곡·약점분석·★ 모델의 정본은 오소리레이팅이다.
> **현재 상태**: 크롤러는 DP ★를 잠정 계산하고 프로필·점수를 업로드한다. 공식 DP·SP ★·r★·SP CPI와 피처 점수는 업로드 완료 통지 뒤 dump-user가 반영한다(2026-10-22 C04·C05, `259a7d2`·`fe42048`).
> 상위 조망: [`../../docs/ohSorry.md`](../../docs/ohSorry.md) · 인덱스: [README.md](README.md)

> ★추정 모델 본체(OSR13.5+/onlyOSR/onlyOSRtoEreter)는 core 가 fetch+eval 하는 **별도 gist lib** 라 이 repo `modules/` 에는 소스가 없습니다. 실제 소스·수식은 [ohSorryRating](../../ohSorryRating/) 의 [`modules/`](../../ohSorryRating/modules/) + [docs/model.md](../../ohSorryRating/docs/model.md). 아래는 "core 가 호출하는 인터페이스" 까지만.

---

## 1. 잠정 별값(★) 추정

core 0.0.416의 `calcOhsorryCore.js:771-788`은 전체 시리즈 크롤에서 `onlyOSRtoEreter.inferEreter`로 잠정 표시 ★와 native ★를 계산한다. 부분 크롤에서는 계산을 건너뛴다. 이 잠정값은 공식 프로필 ★로 저장하지 않는다.

### 1.1 입력
- `allCharts`: 시리즈 크롤 결과에 textage gameLevel을 보강한 차트·램프.
- `ratingData`: ohSorryRating 데이터.
- ereter payload: `{charts: ereterData, players: ereterPlayers}`.

### 1.2 단일 호출 — onlyOSRtoEreter.inferEreter
core는 `OSR13.5+`, `onlyOSR`, `onlyOSRtoEreter` lib을 fetch+eval하고 `inferEreter(allCharts, ratingData, ereterPayload)`의 `ereterStar`·`ohsorryStar`를 잠정값으로 읽는다. 모델 상세는 [ohSorryRating model.md](../../ohSorryRating/docs/model.md)를 참조한다.

### 1.3 부분 크롤
`fullCrawl`이 아니면 데이터가 불완전하므로 잠정 ★ 계산을 건너뛴다. 공식값 조회 실패가 프로필·점수 업로드를 차단하는 조건은 아니다.

### 1.4 공식 별값
공식 `star`·`native_star`·DP `r_star`, SP `sp_cpi`·`sp_star`·SP r★는 점수 업로드 완료 통지 후 dump-user에서 반영한다. ereter 외부 조회값 `ereter_star`는 프로필 업로드에 전달한다.

---

## 2. 피처 점수

DP·SP 피처 점수도 크롤러의 업로드 직후 계산·저장 대상이 아니다. 점수 업로드 완료 통지 후 dump-user에서 공식값을 반영한다. 과거 dbConn 직접 계산 설명은 현행 경로가 아니다.

---

## 3. 추천곡·약점분석·★-모델 — 이관됨 → ohSorryRating

구조개편(ROADMAP §0)으로 **도메인 로직**(추천 풀 분류·8 component 가중합·8배치 mirror/flip·calcWeakness 잔차 벡터·★-모델 수식)은 오소리레이팅이 정본으로 흡수했습니다. core 는 더 이상 `recommend.js`/`calcWeakness.js`/oldOSR 등을 fetch 하지 않습니다.

- 추천 파이프라인(buildPools → 8 component → sample15 → 8배치) · 연습곡(약점) 추천: [ohSorryRating/modules/recommend.js](../../ohSorryRating/modules/recommend.js), [ohSorryRating/docs/](../../ohSorryRating/docs/)
- 약점/강점 분석(calcUserWeakness · chartStrengthMatch8Way · misfinger/trill penalty): [ohSorryRating/modules/calcWeakness.js](../../ohSorryRating/modules/calcWeakness.js), 설계메모 동소 `calcWeakness.md`
- ★-모델(IRT/ridge 계수, tier 채택): [ohSorryRating/docs/model.md](../../ohSorryRating/docs/model.md)
- 표시(추천 토스트·서열표·분석탭 렌더): [ohSorryWeb](../../ohSorryWeb/) (gist-modules)

> 이 계산들은 런타임에 **오소리웹/INF** 가 별값 lib·recommend·calcWeakness 를 직접 fetch 해 수행합니다(코어-free). 본체 core 는 무관.

# architecture — 로딩 구조와 compute 실행 흐름

> wrapper → core 모듈 로딩(모달·프로필·prefetch), 모듈 간 의존 관계, `OhsorryCore.compute()` 의 단계별 실행 흐름, own/rival/여러명 분기를 정리합니다.
> 상위 조망: [`../../docs/ohSorry.md`](../../docs/ohSorry.md) · 인덱스: [README.md](README.md)

> **[구조개편 2C 이후]** core는 시리즈 수집과 Supabase 업로드를 담당한다. DP ★는 잠정 계산하며 공식 ★·r★·SP CPI·피처 점수는 업로드 뒤 dump-user가 반영한다. 결과 렌더·추천·약점·DB(게스트뷰) 모드는 제거됐다.

---

## 1. 진입점과 로딩 체인

```
사용자가 p.eagate.573.jp 콘솔/북마크렛에서 실행
  → gist:ohsorry.js  (wrapper, v3.5.3)
      ① 시리즈 선택 모달 즉시 표시 (시리즈 체크박스 + DP/SP 탭 + IIDX input)
      ② 모듈을 gist 에서 순서대로 fetch+eval (window 전역 등록):
           ohsorry.js:279  OhsorryNorm         (normTitle.js)
           ohsorry.js:280  OhsorryDb           (dbConn.js)
           ohsorry.js:282  OhsorryCrawlSession (crawlSession.js)
           ohsorry.js:283  OhsorryCore         (calcOhsorryCore.js)
           ohsorry.js:284  OhsorryEagateFetch  (eagateFetch.js)
      ③ Core.fetchProfile({isRival:false}) → 모달 상단에 DJ명/SP·DP단위/IIDX ID 채움
      ④ Core.prefetch() 백그라운드 호출 (모달 보는 동안 별값 lib/ereter/textage 미리 fetch)
      ⑤ 시작 → IIDX input 파싱(여러 ID) → 각 대상 own/rival 판정 →
           Core.compute({ mode, rivalToken, seriesList, gameVersion, playStyle, profile, suppressDone })
      ⑥ 완료 박스(1명) 또는 완료 리스트(여러 명, Core.showDoneList)
```

- [`ohsorry.js`](../ohsorry.js) 가 실제 wrapper. `loadModule(url, globalName)` 가 **매 실행 재 fetch+eval**(`ohsorry.js:24-35`) — 버전 갱신 시 stale 전역 방지(core 는 최상위 `var` 라 재eval 안전).
- legacy gist URL `2-calc-score.js` / `rivalOhsorry.js` 는 둘 다 내부에서 `ohsorry.js` 를 fetch+eval 하는 **호환 redirect**(옛 북마크릿 진입점 유지). 라이벌은 별도 진입점이 아니라 모달 IIDX input 으로 통합됨.
- code 모듈은 항상 5개(normTitle·dbConn·crawlSession·core·eagateFetch)를 받는다. crawlSession은 시리즈 큐·동일성 판정·저장 계획을 공용화한다.

### 시리즈 선택 모달 (`ohsorry.js:91-267`)
실행 즉시 표시되고 프로필은 나중에 `fillProfile(profile)` 로 채움.
- **시즌 탭 + 시리즈 체크박스 34개**: 시즌 33 Sparkle Shower / 34 ZINRAI(기본 34). 시즌 33 선택 시 34 체크박스 비활성화·해제. 기본 전체 선택, 10시리즈 단위 그룹 토글(역순 30~34/29~20/19~10/9~1) + 전체 토글.
- **DP/SP 탭**: own·rival 공통 — DP 누르면 DP만, SP 누르면 SP만 크롤·업로드.
- **IIDX input**: 기본=본인 ID(프로필 fetch 후 채움). 다른 ID 입력 시 라이벌, 여러 ID(공백·쉼표)면 순차 처리.
- 결과는 `compute()` 의 `opts.seriesList`(eamuse list 값 0~33; 시즌 33은 0~32), `opts.gameVersion`('33'|'34'), `opts.playStyle`('DP'|'SP') 로 전달. core 직접 호출에서 `gameVersion` 생략 시 33.

---

## 2. 모듈 의존 관계

`window.Ohsorry*` 전역으로 느슨하게 결합. core 가 다른 code 모듈을 직접 import 하지 않고, **런타임에 gist 에서 별값 lib 을 더 fetch** 합니다.

| 전역 | 파일 | 누가 로드 | core 가 호출 |
|------|------|-----------|--------------|
| `OhsorryNorm` | normTitle.js | wrapper | `norm(title)` (매칭 키. dbConn 도 동일 모듈) |
| `OhsorryDb` | dbConn.js | wrapper | `uploadResult()`, `uploadWebCrawlPlan()`, `notifyUploadComplete()` |
| `OhsorryCore` | calcOhsorryCore.js | wrapper | 본체 |
| `OhsorryEagateFetch` | eagateFetch.js | wrapper | `collectCharts(ctx)` (series 크롤) |
| `OhsorryCrawlSession` | crawlSession.js | wrapper | `runQueue`, `resolveObservation`, `finalizeIdentity`, `buildPlan` |
| `OSR135`/`onlyOSR`/`onlyOSRtoEreter` 등 | gist `.js` lib | core가 gist fetch | DP ★ 잠정 추정. 공식값은 dump-user 뒤 반영 |

> 구버전 `OhsorryRender`/`OhsorryRecommend`/`OhsorryWeakness`/`OhSorryShelf` + oldOSR/osr/adopt lib 는 core 가 더 이상 로드하지 않음(이관·제거). 추천/렌더는 **오소리웹**이 별값 lib·렌더 모듈을 직접 fetch 해 처리.

### 외부 데이터/lib fetch + 캐시 (`__loadWithCache`)
core 의 `__loadWithCache(url, cacheKey, isJson)`(`calcOhsorryCore.js:272`) 가 **memory cache → network fetch → localStorage** 순 fallback.
- `window.__ohsorryLibCache` : 페이지 lifetime memory cache. 두 번째(여러 명 처리 시 2번째 대상부터) 호출은 fetch skip.
- ereter-data.json 은 별도 캐시(`__ERETER_CACHE_KEY='ereter_dp_diff_v4'`, TTL 24h) + `window.__ohsorryEreterCache` memory cache.
- `Core.prefetch`(=`__loadCoreData`) 와 `compute` 가 같은 캐시를 공유 — 모달에서 미리 prefetch 했으면 compute 가 캐시 hit 으로 즉시 진행.

---

## 3. compute() 실행 흐름

`OhsorryCore.compute(opts)`의 현재 단계는 `calcOhsorryCore.js:580-1014`다.

| 단계 | 코드 | 내용 |
|------|------|------|
| 0 | `:590-598` | `__loadCoreData()`로 데이터와 lib 로드 |
| 1 | `:600-618` | 곡명 정규화와 인덱싱 |
| 2 | `:619-637` | 시즌·시리즈·SP/DP 결정 |
| 3·4 | `:638-705` | `collectCharts`와 crawlSession 시리즈 큐로 수집 |
| 4.5 | `:706-744` | textage로 gameLevel·noteCount 보강 |
| 4.6 | `:745-763` | 유령 차트 제거 |
| 5 | `:764-769` | lv12 플레이 수 판정 |
| 5.5 | `:770-790` | 전체 크롤에서 DP ★ 잠정 계산, 부분 크롤은 건너뜀 |
| 5.6 | `:791-802` | own 프로필 재사용 또는 rival 프로필 조회 |
| SP | `:803-902` | SP 프로필·점수 계획 업로드, 저장 건수 있을 때 완료 통지 |
| 6 | `:904-967` | DP 프로필·점수 payload와 저장 계획 준비 |
| 7 | `:968-1013` | DP `uploadResult` 호출, 결과 확인·완료 안내 |

### lampToScore 와 점수 매칭
점수 저장은 crawlSession의 시리즈별 판정과 저장 계획을 사용한다. 점수 또는 플레이 램프가 있는 행을 계획에 반영하며 업로드는 1000행씩 처리.

---

## 4. mode·playStyle 분기

`opts.mode`('own'|'rival') + `opts.playStyle`('DP'|'SP') 조합. (구 dbData/statsOnly/noRender/headless 모드는 제거됨.)

| 모드 | 트리거 | 동작 |
|------|--------|------|
| **own DP** | IIDX input = 본인 ID + DP 탭 | series 크롤 → 잠정 ★ 계산 → 프로필·점수 업로드 → 완료 박스 |
| **own SP** | 본인 ID + SP 탭 | SP(style=0) 크롤 → SP1~12(BEGINNER 제외) 프로필·점수 업로드 → 완료 박스 |
| **rival DP/SP** | 다른 ID 입력 | rival 토큰·프로필과 선택 스타일 시리즈를 수집해 대상 프로필·점수를 업로드 |
| **여러 명** | input 에 ID 여러 개(공백·쉼표) | 각 ID 순차 처리(`suppressDone:true`), 끝에 `Core.showDoneList` 로 한 줄 리스트 |

- own 은 wrapper 가 모달에서 받은 `opts.profile` 재사용(status.html 이중 fetch 안 함). rival 은 core 가 rival_status.html 로 프로필 fetch.
- 공식 별값의 조회 성공 여부는 프로필 업로드를 차단하지 않는다. 공식값은 업로드 후 dump-user가 반영한다.

---

## 5. supabase 업로드 트리거 위치

DP는 `calcOhsorryCore.js:970-973`에서 저장 계획과 함께 `OhsorryDb.uploadResult`를 호출한다. 프로필 성공 후 점수 계획을 업로드하고 저장 건수가 있으면 `notifyUploadComplete`를 호출한다. SP는 `:811-870`에서 `uploadWebCrawlPlan`과 완료 통지를 직접 호출한다. 점수와 프로필만 업로드하며 공식 별값·피처 점수는 dump-user 뒤 반영된다.

자세한 RPC/페이로드는 [modules.md](modules.md#dbconnjs--supabase-통신) 참고.

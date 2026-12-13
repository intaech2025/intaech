# 기종 트리 데이터 규약 (범주 → 브랜드 → 시리즈 → 기종)

`index.html`의 4단 탐색 트리와, 별도로 조사 중인 `data/domestic-models.json` 결과를
나중에 합칠 때 쓰는 키 이름입니다. 페이지 안에서는 `MODELS[]` 배열의 각 항목이 같은 필드를 씁니다.

## 필드

| 필드 | 의미 | 예 |
| --- | --- | --- |
| `id` | 기종 고유 키(URL 해시·로그에 사용) | `galaxy_fold8`, `surface_pro12` |
| `cat` | 범주 | `스마트폰`, `노트북`, `태블릿`, `워치·오디오`, `카메라·촬영·드론`, `게임기·핸드헬드`, `AI 글래스·직구 웨어러블` |
| `brand` | 브랜드 | `애플`, `삼성`, `Microsoft`, `레노버`, `DJI` |
| `series` | 시리즈 | `아이폰`, `갤럭시 Z`, `서피스 프로`, `오즈모` |
| `name` | 화면에 보이는 기종명 | `갤럭시 Z 폴드 8 / 폴드 8 울트라` |
| `sub` | 한 줄 설명 | `삼성 폴더블 · 폴드 등급` |
| `msrp` | 출고가 참고값(원). 모르면 `0` | `2278100` |
| `msrpEst` | 출고가가 근사치·미확인인지 | `true` / `false` |
| `repair` | 공식 수리비 요약(모르면 "확인 필요") | `화면 55.9만 …` |
| `subsEligible` | 삼성 AI 구독클럽 가입 대상 여부 | `true`(폴드8·플립8·S26 FE) |
| `domestic` | 국내 정식 발매 여부 (false면 트리 대신 '참고' 줄에만) | `true` / `false` |
| `hasInsurance` | 가입 가능한 보험·케어가 확인됐는지 | `true` / `false` |
| `status` | `active`(보험 있음) / `standby`(보험 대기 품목) | `standby` |
| `lastChecked` | 마지막 확인일 | `2026-12-14` |
| `watchFor` | 대기 중 감시 대상 | `insurance` |
| `plans` | 보험·케어 상품 카드 배열 | 아래 참고 |

`plans[]`의 각 항목: `name`, `price`(문자열), `ded`, `hit`, `loss`, `note`, `src`, `url`, `cta`,
`ok(state)`, `why`, `unknown`(요금 미공개 → 비용 계산 제외), `isSubs`(구독 상품).

## 탭 노출 규칙

- 주 범주 탭(스마트폰·태블릿·노트북·워치/오디오·카메라·게임기·AI글래스·전체): `domestic && hasInsurance`
- `기타 물품`(보험 대기 품목): `domestic && !hasInsurance` — 기종의 원래 `cat` 배지를 함께 표시하고 STEP 4 비교에서는 제외합니다.
- `domestic === false`(예: 국내 미출시 픽셀): 트리에서 빠지고 목록 아래 '참고' 줄에서만 열 수 있습니다.

`hasInsurance`를 `true`로 바꾸고 `status`를 `active`로 바꾸면 그 기종은 다음 렌더에서 자동으로 주 범주로 올라갑니다(코드에 별도 분기 없음).

## URL 해시

`#<범주>/<브랜드>/<시리즈>/<기종 id>` — 각 조각은 슬러그(`camera`, `dji`, `osmo`) 또는
한글 이름 그대로(`카메라·촬영·드론`) 둘 다 받습니다. 기종 조각이 없으면 그 시리즈 첫 기종으로 맞춥니다.
예: `#camera/dji/osmo`, `#tablet/microsoft/surface-pro`, `#phone/samsung/galaxy-z`.

## 합칠 때

`domestic-models.json`의 항목을 `EXTRA_MODELS`와 같은 형태
(`[id, cat, brand, series, name, sub]`)로 옮기면 트리에 자동으로 붙습니다.
출고가·수리비가 확인된 항목은 `META`에 `{ msrp, est }`로 넣습니다.

## 구독클럽 데이터 (`data/subscription-club.json`)

`{ programName, status: "closed"|"open", statusChecked, note, targets: [{ model, modelName, terms: [{months, monthlyKrw, residualPct}], src, checked }] }`

- `status: "open"` 으로 바꾸면 그 기종의 구독이 '신규 가입 가능'으로 바뀌고 계산 기본 안에 들어갑니다.
- `targets` 에 없는 기종 id 를 추가하면 페이지가 기종 스텁(이름·브랜드·시리즈)을 만들어 트리에 자동으로 올립니다(출고가·수리비는 '확인 필요').
- `status: "closed"` 는 카드에 `신규 가입 종료` 배지를 붙이고 STEP 4 기본 계산에서 빼며, '기존 가입자 조건으로 비교' 토글로만 계산에 넣습니다.
- 페이지는 이 파일을 GET 으로 한 번 읽어 내장 사본을 덮어쓰고, 실패하면 내장 사본으로 동작합니다(사용자 정보 전송 없음).

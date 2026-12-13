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
| `plans` | 보험·케어 상품 카드 배열 | 아래 참고 |

`plans[]`의 각 항목: `name`, `price`(문자열), `ded`, `hit`, `loss`, `note`, `src`, `url`, `cta`,
`ok(state)`, `why`, `unknown`(요금 미공개 → 비용 계산 제외), `isSubs`(구독 상품).

## URL 해시

`#<범주>/<브랜드>/<시리즈>/<기종 id>` — 각 조각은 슬러그(`camera`, `dji`, `osmo`) 또는
한글 이름 그대로(`카메라·촬영·드론`) 둘 다 받습니다. 기종 조각이 없으면 그 시리즈 첫 기종으로 맞춥니다.
예: `#camera/dji/osmo`, `#tablet/microsoft/surface-pro`, `#phone/samsung/galaxy-z`.

## 합칠 때

`domestic-models.json`의 항목을 `EXTRA_MODELS`와 같은 형태
(`[id, cat, brand, series, name, sub]`)로 옮기면 트리에 자동으로 붙습니다.
출고가·수리비가 확인된 항목은 `META`에 `{ msrp, est }`로 넣습니다.

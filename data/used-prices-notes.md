# STEP 5 참고 중고가 — 2026-12-15 조사 기록

STEP 5(처분·시세)의 기본값을 **고정 감가 공식**에서 **공개 시세 실측 중간값**으로 바꾸면서, 기종별로 무엇을
어디서 읽었는지 남긴 기록입니다. 화면에 쓰이는 값은 `data/used-prices.json`(없으면 `index.html` 내장 사본)입니다.

## 원칙
1. **실측**: 공개 시세 페이지에 표시된 값을 2026-12-15에 직접 읽어 기록했습니다. 표본 수(n)와 그 값이 기준으로 삼은
   용량·구성(cap), 출처 URL을 함께 남겼습니다.
2. **추정**: 실측값이 없는 기종은 값을 지어내지 않고, 같은 계열 실측 중간값 × 출고가 비율로만 계산해
   화면에도 "추정"이라고 표시했습니다(근거 문구를 값 옆에 노출).
3. **미확인**: 실측도 출고가도 없어 값을 만들 수 없는 기종은 `null`로 두고, 화면에서는 직접 입력을 안내합니다.

## 출처
| 출처 | URL | 갱신 | 쓰는 값 |
|---|---|---|---|
| 세티즌 중고시세 | https://price.cetizen.com/price.php | 매일 | 에스크로 실제 거래 평균(일부 기종) |
| 신중 | https://sinjoong.kr/price | 12시간 | 번개장터·중고나라·N플리마켓·헬로마켓 판매 희망가 중간값 + 거래 구간 |
| CamPrice | https://camprice.kr | 일 단위 | 카메라 바디 판매완료 평균·거래 구간 |
| 피씨시세 | https://pcsise.space | 최근 60일 | 아이패드 프로 11 호가 중앙값 |
| 중고모아 | https://junggomoa.kr | 일 단위 | 아이패드 프로 13인치 표본 평균 |
| 모아줌 | https://moajung.com | 일 단위 | LG 그램 중간값 |
| TTM | https://shop.ttm.im | 180일 실거래 | 레노버 씽크패드 리퍼 실거래 |

> 시세 페이지는 **인용·링크아웃만** 합니다. 번개장터·당근은 약관상 자동 수집이 금지되어 있어 크롤링하지 않았고,
> 집계 사이트가 공개한 값도 우리 DB로 재배포하지 않고 기종별 참고값으로만 씁니다.

## 실측값 (65종)
| 기종 | id | 중간값(원) | 거래 구간(원) | 기준 용량·구성 | 표본 | 출처 | 링크 | 비고 |
|---|---|---|---|---|---|---|---|---|
| 아이폰 듀오 (iPhone Duo) | `iphone_duo` | 2,950,000 | 2,640,000~3,550,000 | 256GB | 56 | 신중 시세집계 | https://sinjoong.kr/price/iphone-duo |  |
| 아이폰 18 프로 맥스 | `iphone_18pm` | 2,070,000 | 1,790,000~2,500,000 | 256GB | 52 | 신중 시세집계 | https://sinjoong.kr/price/iphone-18-pro-max |  |
| 아이폰 18 프로 | `iphone_18p` | 1,715,000 | 1,500,000~1,970,000 | 256GB | 48 | 신중 시세집계 | https://sinjoong.kr/price/iphone-18-pro |  |
| 아이폰 17 | `iphone_17` | 984,000 | 800,000~1,200,000 | 256GB | 35 | 신중 시세집계 | https://sinjoong.kr/price/iphone-17 |  |
| 아이폰 17e | `iphone_17e` | 655,000 | - | 256GB | - | 세티즌 | https://price.cetizen.com/price.php?product_no=8870&storage=256 | 세티즌 실거래 평균 |
| 아이폰 Air | `iphone_air` | 1,100,000 | 830,000~1,300,000 | 256GB | 53 | 신중 시세집계 | https://sinjoong.kr/price/iphone-air |  |
| 갤럭시 Z 폴드 8 / 폴드 8 울트라 | `galaxy_fold8` | 1,850,000 | 1,500,000~2,180,000 | 256GB | 65 | 신중 시세집계 | https://sinjoong.kr/price/galaxy-z-fold8 | 폴드8 울트라 256GB는 별도 180만원 선 |
| 갤럭시 Z 플립 8 | `galaxy_flip8` | 1,210,000 | 980,000~1,450,000 | 256GB | 56 | 신중 시세집계 | https://sinjoong.kr/price/galaxy-z-flip8 |  |
| 갤럭시 S26 / S26+ / S26 울트라 | `galaxy_s26` | 781,000 | 700,000~940,000 | 256GB | 27 | 신중 시세집계 | https://sinjoong.kr/price/galaxy-s26 | S26 울트라 256GB는 별도 125만원 선 |
| 갤럭시 S25 시리즈 | `galaxy_s25` | 620,000 | 570,000~670,000 | 256GB | 37 | 신중 시세집계 | https://sinjoong.kr/price/galaxy-s25 | S25 울트라 256GB는 별도 88.3만원 |
| 갤럭시 A 시리즈 | `galaxy_a` | 420,000 | - | 128GB | - | 세티즌 | https://price.cetizen.com/price.php?product_no=8898&storage=128 | 갤럭시A37 실거래 평균 |
| 갤럭시 S26 FE | `galaxy_s26fe` | 761,000 | - | 256GB | - | 세티즌 | https://price.cetizen.com/price.php?product_no=8983&storage=256 | 세티즌 실거래 평균 |
| 맥북 에어 13 (M5) | `macbook_air13` | 1,865,000 | 1,600,000~2,450,000 | 13인치 | 68 | 신중 시세집계 | https://sinjoong.kr/price/macbook-air-m5 |  |
| 맥북 프로 14 (M5 Pro/Max · M6) | `macbook_pro14` | 2,500,000 | 2,000,000~2,900,000 | 14인치 | 27 | 신중 시세집계 | https://sinjoong.kr/price/macbook-pro-m5 | 16GB/512GB 중심 |
| 갤럭시 북 Pro | `galaxy_book_pro` | 1,600,000 | 1,350,000~1,900,000 | 16인치 | 22 | 신중 시세집계 | https://sinjoong.kr/price/galaxy-book5-pro | 갤럭시북5 프로 기준 |
| LG 그램 / 그램 Pro | `lg_gram` | 612,000 | 299,000~890,000 | 기본형 | 78 | 모아줌 | https://moajung.com/price/LG%EA%B7%B8%EB%9E%A8 | 울트라·프로 계열이 섞인 기본형 중간값 |
| 아이패드 프로 13 (M5) | `ipad_pro13` | 2,175,000 | 1,700,000~2,670,000 | 13인치 | 12 | 중고모아 | https://junggomoa.kr/price/ipad-pro-m5 | 13인치 표본 평균 |
| 아이패드 프로 11 (M5) | `ipad_pro11` | 1,300,000 | 1,090,000~1,500,000 | 11인치 256GB Wi-Fi | 75 | 피씨시세 | https://pcsise.space/price/태블릿/iPad-Pro-11-M5 | 호가 중앙값 |
| 아이패드 에어 11 (M4) | `ipad_air11` | 928,000 | - | 11인치 128GB Wi-Fi | - | 세티즌 | https://price.cetizen.com/price.php?product_no=8853&storage=128 | 세티즌 실거래 평균 |
| 아이패드 미니 (A20 Pro) | `ipad_mini` | 620,000 | 550,000~790,000 | 8.3인치 | 68 | 신중 시세집계 | https://sinjoong.kr/price/ipad-mini-7 | 아이패드 미니 7 기준 |
| 아이패드 (A16) | `ipad_base` | 550,000 | 450,000~720,000 | 11인치 | 44 | 신중 시세집계 | https://sinjoong.kr/price/ipad-11 | 아이패드 11세대(A16) 기준 |
| 갤럭시 탭 S 시리즈 | `galaxy_tab_s` | 900,000 | 750,000~1,130,000 | 탭S10+ | 29 | 신중 시세집계 | https://sinjoong.kr/price/galaxy-tab-s10-plus | 탭S11 울트라는 별도 126만원 |
| 갤럭시 탭 A 시리즈 | `galaxy_tab_a` | 339,000 | - | 128GB | - | 세티즌 | https://price.cetizen.com/price.php?product_no=8955&storage=128 | 갤럭시탭A11+ 실거래 평균 |
| 애플워치 시리즈 12 | `apple_watch_series` | 470,000 | 329,000~885,000 | 45mm | 65 | 신중 시세집계 | https://sinjoong.kr/price/apple-watch-11 | 애플워치 11(직전 세대) 실측 |
| 애플워치 울트라 4 | `apple_watch_ultra` | 820,000 | 720,000~900,000 | 49mm | 45 | 신중 시세집계 | https://sinjoong.kr/price/apple-watch-ultra-3 | 애플워치 울트라 3(직전 세대) 실측 |
| 애플워치 SE 3 | `apple_watch_se` | 266,000 | - | 40mm | - | 세티즌 | https://price.cetizen.com/price.php?product_no=8909&storage=0 | 애플워치 SE3 세티즌 실거래 |
| 에어팟 프로 3 | `airpods_pro3` | 228,000 | 180,000~265,000 | 기본 | 76 | 신중 시세집계 | https://sinjoong.kr/price/airpods-pro-3 |  |
| 에어팟 맥스 2 | `airpods_max2` | 395,000 | 290,000~500,000 | 기본 | 76 | 신중 시세집계 | https://sinjoong.kr/price/airpods-max | 에어팟 맥스 실측 |
| 갤럭시 워치 | `galaxy_watch` | 260,000 | 220,000~338,000 | 44mm | 50 | 신중 시세집계 | https://sinjoong.kr/price/galaxy-watch8 | 갤럭시 워치8 실측 |
| 갤럭시 워치 울트라 | `galaxy_watch_ultra` | 480,000 | 335,000~658,000 | LTE | 55 | 신중 시세집계 | https://sinjoong.kr/price/galaxy-watch-ultra |  |
| 갤럭시 버즈 | `galaxy_buds` | 88,000 | 60,000~150,000 | 기본 | 14 | 신중 시세집계 | https://sinjoong.kr/price/galaxy-buds3 | 버즈3 표본 14건 |
| 소니 미러리스 (A7M5·A7R5·A1M2 등) | `sony_mirrorless` | 2,390,000 | 2,060,000~2,830,000 | A7 V 바디 | 39 | CamPrice | https://camprice.kr/cameras/sony-a7-v | 대표 모델 A7 V(A7M5) 실측 |
| 소니 알파 A7 V | `sony_a7v` | 2,390,000 | 2,060,000~2,830,000 | 바디 | 39 | CamPrice | https://camprice.kr/cameras/sony-a7-v | 판매완료 평균 / 보통 거래 구간 |
| 소니 알파 A1 II | `sony_a1ii` | 5,920,000 | 5,800,000~6,050,000 | 바디 | 7 | CamPrice | https://camprice.kr/cameras/sony-a1-ii | 최근 90일 거래 7건 |
| 소니 ZV-E10 II | `sony_zve10m2` | 1,095,000 | 940,000~1,350,000 | 바디 | 34 | 신중 시세집계 | https://sinjoong.kr/price/sony-zv-e10-m2 |  |
| 소니 알파 A7C II | `sony_a7cm2` | 1,850,000 | 1,680,000~2,300,000 | 바디 | 55 | 신중 시세집계 | https://sinjoong.kr/price/sony-a7c2 |  |
| 캐논 미러리스 (EOS R5 II·R6 III 등) | `canon_body` | 2,510,000 | 2,280,000~2,680,000 | R6 Mark III | 20 | CamPrice | https://camprice.kr/cameras/canon-eos-r6-iii | 대표 모델 R6 Mark III 실측 |
| DJI Mini 5 Pro (드론) | `dji_mini5` | 1,195,000 | 950,000~1,400,000 | 기본 | 36 | 신중 시세집계 | https://sinjoong.kr/price/dji-mini-5-pro |  |
| 닌텐도 스위치 2 | `switch2` | 655,000 | 500,000~749,000 | 기본 | 44 | 신중 시세집계 | https://sinjoong.kr/price/nintendo-switch-2 |  |
| 스팀덱 OLED | `steamdeck_oled` | 760,000 | 650,000~920,000 | 기본 | 56 | 신중 시세집계 | https://sinjoong.kr/price/steam-deck-oled |  |
| ROG Ally / ROG Xbox Ally | `rog_ally` | 550,000 | 460,000~620,000 | 기본 | 20 | 신중 시세집계 | https://sinjoong.kr/price/rog-ally | Ally X는 별도 86.5만원 |
| 레이밴 메타 (2세대 69만 / 3세대 74만) | `rayban_meta` | 585,000 | 500,000~700,000 | 2세대 | 12 | 신중 시세집계 | https://sinjoong.kr/price/rayban-meta-2 | 3세대는 별도 69.5만원 |
| 오클리 메타 (HSTN 72만 / 뱅가드 90만) | `oakley_meta` | 710,000 | 700,000~800,000 | 뱅가드 | 11 | 신중 시세집계 | https://sinjoong.kr/price/oakley-meta-vanguard | HSTN은 별도 50만원 |
| 소니 ZV-E1 | `sony_zve1` | 1,630,000 | 1,590,000~1,740,000 | 바디 | 7 | CamPrice | https://camprice.kr/cameras/sony-zv-e1 | 최근 30일 거래 7건 |
| 소니 FX3 | `sony_fx3` | 3,320,000 | 3,130,000~3,900,000 | 바디 | 7 | CamPrice | https://camprice.kr/cameras/sony-fx3 | 최근 30일 거래 7건 |
| 캐논 EOS R6 Mark III | `canon_r6m3` | 2,510,000 | 2,280,000~2,680,000 | 바디 | 20 | CamPrice | https://camprice.kr/cameras/canon-eos-r6-iii |  |
| 캐논 EOS R50 | `canon_r50` | 650,000 | 620,000~700,000 | 바디 | 10 | CamPrice | https://camprice.kr/cameras/canon-eos-r50 |  |
| 캐논 파워샷 G7 X Mark III | `canon_g7x3` | 1,300,000 | - | 기본 | 30 | 신중 시세집계 | https://sinjoong.kr/price/canon-g7x-mark-iii | 집계 매물 30건 중간값 |
| 니콘 Z6III | `nikon_z6iii` | 1,980,000 | 1,780,000~2,250,000 | 바디 | 12 | CamPrice | https://camprice.kr/cameras/nikon-z6-iii |  |
| 니콘 Z8 | `nikon_z8` | 3,030,000 | 2,400,000~3,600,000 | 바디 | 11 | CamPrice | https://camprice.kr/cameras/nikon-z8 | 판매완료 최저~최고 |
| 후지필름 X-T5 | `fuji_xt5` | 1,700,000 | 1,500,000~1,950,000 | 바디 | 41 | CamPrice | https://camprice.kr/cameras/fujifilm-x-t5 |  |
| 파나소닉 LUMIX S5 II | `lumix_s5ii` | 1,510,000 | 1,300,000~1,900,000 | 바디 | 10 | CamPrice | https://camprice.kr/cameras/panasonic-lumix-s5-ii |  |
| 라이카 Q3 | `leica_q3` | 7,260,000 | 6,200,000~9,000,000 | 일체형 | 7 | CamPrice | https://camprice.kr/cameras/leica-q3 | 최근 90일 거래 7건 |
| 라이카 M11 | `leica_m11` | 9,000,000 | - | 바디 | 1 | CamPrice | https://camprice.kr/cameras/leica-m11 | 최근 1년 1건뿐 — 표본 부족 |
| 고프로 HERO13 Black | `gopro_hero13` | 430,000 | 300,000~670,000 | 기본 | 21 | CamPrice | https://camprice.kr/cameras/gopro-hero13-black |  |
| 닌텐도 스위치 라이트 | `switch_lite` | 160,000 | 115,000~215,000 | 기본 | 56 | 신중 시세집계 | https://sinjoong.kr/price/nintendo-switch-lite |  |
| 플레이스테이션 5 | `ps5` | 750,000 | 500,000~900,000 | 기본 | 79 | 신중 시세집계 | https://sinjoong.kr/price/ps5 | 슬림 디스크 89.5만 / 디지털 76.5만 |
| 플레이스테이션 5 프로 | `ps5_pro` | 1,600,000 | 1,200,000~1,700,000 | 기본 | 37 | 신중 시세집계 | https://sinjoong.kr/price/ps5-pro |  |
| 플레이스테이션 포탈 | `ps_portal` | 350,000 | 280,000~450,000 | 기본 | 24 | 신중 시세집계 | https://sinjoong.kr/price/playstation-portal |  |
| 엑스박스 시리즈 X | `xbox_series_x` | 640,000 | 499,000~890,000 | 기본 | 27 | 신중 시세집계 | https://sinjoong.kr/price/xbox-series-x |  |
| 엑스박스 시리즈 S | `xbox_series_s` | 430,000 | 300,000~500,000 | 기본 | 25 | 신중 시세집계 | https://sinjoong.kr/price/xbox-series-s |  |
| ROG Ally X | `ally_x` | 865,000 | 700,000~1,100,000 | 기본 | 26 | 신중 시세집계 | https://sinjoong.kr/price/rog-ally-x |  |
| 소니 WH-1000XM6 | `sony_wh1000xm6` | 370,000 | 320,000~420,000 | 기본 | 57 | 신중 시세집계 | https://sinjoong.kr/price/sony-wh-1000xm6 |  |
| 보스 QuietComfort Ultra | `bose_qcultra` | 330,000 | 250,000~395,000 | 기본 | 54 | 신중 시세집계 | https://sinjoong.kr/price/bose-qc-ultra |  |
| 레노버 씽크패드 X1 카본 | `lenovo_thinkpad` | 433,500 | 384,000~494,000 | 14인치 | 5 | TTM(리퍼 실거래) | https://shop.ttm.im/price/lenovo-laptop | X1 카본 Gen7 리퍼 실거래 |

## 추정값 (20종)
| 기종 | id | 추정 중간값(원) | 근거 |
|---|---|---|---|
| 레드미 노트 14 프로 5G | `redmi_note14pro` | 240,000 | 홍미노트13프로 세티즌 실거래 25만 기준, 후속 모델 소폭 하향 |
| 맥북 에어 15 (M5) | `macbook_air15` | 2,120,000 | 맥북 에어 13 실측 × 출고가 비율(249만/219만) |
| 맥북 프로 16 (M5 Max) | `macbook_pro16` | 3,790,000 | 맥북 프로 14 실측 × 출고가 비율(499만/329만) |
| 맥북 네오 13 (MacBook Neo) | `macbook_neo` | 1,010,000 | 맥북 에어 13 실측 잔존율(85%)을 출고가 119만에 적용 |
| 갤럭시 북 (일반) | `galaxy_book` | 1,100,000 | 갤럭시북 프로 실측 잔존율(54%)을 출고가 203.5만에 적용 |
| 일반 노트북 (삼성·LG 외) | `laptop_other` | 470,000 | 그램·갤럭시북 실측 잔존율 약 50%를 출고가 130만에 적용 |
| 아이패드 에어 13 (M4) | `ipad_air13` | 1,150,000 | 아이패드 에어 11 실측 × 출고가 비율(154.9만/124.9만) |
| 애플워치 에르메스 | `apple_watch_hermes` | 1,410,000 | 애플워치 울트라 실측 잔존율(66%)을 출고가 214.9만에 적용 |
| 에어팟 5 | `airpods_5` | 120,000 | 에어팟 프로3 실측 22.8만의 보급형 비율(0.53) |
| 갤럭시 링 | `galaxy_ring` | 260,000 | 갤럭시 워치 실측 잔존율(52%)을 출고가 49.94만에 적용 |
| 소니 WF-1000XM6 | `sony_wf1000xm6` | 220,000 | WH-1000XM6 실측 37만의 이어폰 비율(0.6) |
| DJI Mavic 4 Pro (드론) | `dji_mavic4` | 1,640,000 | 미니 4 프로 실측(85만/출고가 119만=71%)을 Mavic 4 Pro 출고가 229만에 적용 |
| DJI Air 3S (드론) | `dji_air3s` | 1,140,000 | 미니 4 프로 실측 잔존율(71%)을 Air 3S 출고가 159만에 적용 |
| DJI Osmo Pocket 4 | `dji_pocket4` | 540,000 | 오즈모 포켓3 실측 50만 기준, 후속 모델 소폭 상향 |
| DJI Osmo Action 6 | `dji_action6` | 430,000 | 오즈모 액션5 프로 실측 45만 기준, 최신 모델 소폭 하향 |
| 인스타360 X4 Air | `insta360_x4air` | 420,000 | 인스타360 X4 실측 40만 기준 |
| 인스타360 GO 3S | `insta360_go3s` | 300,000 | 인스타360 X4 실측 40만의 75%(초소형) |
| 인스타360 Ace Pro 2 | `insta360_acepro2` | 430,000 | 액션캠 실측(액션5 프로 45만) 기준 |
| 스팀덱 LCD | `steamdeck_lcd` | 570,000 | 스팀덱 OLED 실측의 75%(LCD 구형) |
| 가민 포러너 275 | `garmin_forerunner` | 400,000 | 포러너 265 실측 약 38만 기준, 신형 275 소폭 상향 |

## 미확인 (34종)
실측 시세·출고가가 모두 확인되지 않아 값을 만들지 않았습니다. 화면에서는 "출고가·공개 시세가 확인되지 않은 기종"으로
안내하고 5개 시세 링크 + 직접 입력을 제공합니다.

| 기종 | id |
|---|---|
| 구글 픽셀 (국내 미출시) | `pixel_11` |
| 샤오미 17T | `xiaomi_17t` |
| 샤오미 17 울트라 | `xiaomi_17_ultra` |
| 샤오미 15T 프로 | `xiaomi_15tpro` |
| 레노버 아이디어 탭 프로 12.7 | `lenovo_ideatab_pro127` |
| 레노버 리전 탭 Y700 | `lenovo_legion_y700` |
| 레노버 아이디어 탭 | `lenovo_ideatab` |
| 서피스 프로 12 (인텔) | `surface_pro12` |
| 서피스 프로 12인치 (퀄컴) | `surface_pro12_qc` |
| 서피스 프로 11 (인텔/퀄컴) | `surface_pro11` |
| 서피스 프로 10 | `surface_pro10` |
| 소니 FE 렌즈 | `sony_lens` |
| 캐논 RF 렌즈 | `canon_lens` |
| DJI RS 5 (짐벌) | `dji_rs5` |
| DJI Osmo Mobile 8 (짐벌) | `dji_osmo_mobile8` |
| 이븐 리얼리티즈 G2 (109.9만) | `even_g2` |
| XREAL 1S / One Pro (XR 글래스) | `xreal` |
| RayNeo / 기타 직구 스마트글래스 | `rayneo` |
| 니콘 쿨픽스 P1100 | `nikon_p1100` |
| 후지필름 GFX100S II | `fuji_gfx100s2` |
| 파나소닉 LUMIX GH7 | `lumix_gh7` |
| OM SYSTEM OM-1 Mark II | `om1mk2` |
| 레노버 리전 고 | `legion_go` |
| 레노버 리전 고 S | `legion_go_s` |
| MSI 클로 8 AI+ | `msi_claw` |
| 아야네오 포켓 S | `ayaneo_pocket_s` |
| 젠하이저 모멘텀 True Wireless 4 | `senn_mtws4` |
| 가민 피닉스 8 | `garmin_fenix` |
| 구글 픽셀 워치 | `pixel_watch` |
| 레노버 아이디어패드 슬림 5 | `lenovo_ideapad` |
| ASUS 젠북 14 OLED | `asus_zenbook` |
| HP 스펙터 x360 14 | `hp_spectre` |
| 델 XPS 14 | `dell_xps14` |
| 샤오미 패드 7 | `xiaomi_pad7` |

## 파손 시세 기준
정상 중간값 × **45%**로 시작합니다. 근거(2026-12-15 실측):
- 민팃 등급별: 갤럭시 S26 울트라 256GB A급 915,000 / B 830,000 / C 750,000 / **D(파손) 310,000** → D급은 A급의 34%
- 파손 매물 호가: 아이패드 프로 11 M5 256GB 액정파손 499,000 vs 정상 호가 중앙 1,300,000 → 38%
- 위 값들은 화면 깨짐 같은 중증 파손이라, 수리 가능한 경증 파손 기준으로 45%를 시작값으로 두었습니다.

## 한계
- 값은 **판매 희망가 중간값(신중)** 또는 **실거래 평균(세티즌)** 으로, 같은 기종이라도 상태·구성품·지역에 따라 달라집니다.
- 집계 사이트의 표본은 각 사가 밝힌 매물 수이며, 하루 단위로 흔들립니다.
- 실측 65종 · 추정 20종 · 미확인 34종(118종 + 국내 미출시 1종)입니다. 미확인 기종은 값이 확인되는 대로 채웁니다.
- 이 문서는 법률 자문이 아니며, 시세 페이지 약관은 `data/used-market-research.md` §3을 따릅니다.

## 용량(저장 공간)에 따른 조정 — 2026-12-15 추가
- 위 표의 값은 **기준 용량**(`cap` 항목: 아이폰·갤럭시 256GB, 아이패드 에어 128GB, 아이패드 프로 256GB, 맥북 512GB/1TB 등) 시세입니다.
- 화면(STEP ⑤)에서 사용자가 다른 용량을 고르면, 기준 용량 시세에 **용량 단차 배수**를 곱해 보여 줍니다. 배수는 2026-12-15 세티즌 용량별 시세에서 확인한 실제 차이를 씁니다.
  - 아이폰 +11%/단계(아이폰 17 256GB 897,000 → 512GB 997,000), 갤럭시 바형 +5%(S26 848,000 → 891,000), 폴더블 +15%(플립8 1,065,000 → 1,220,000), 태블릿·노트북 +9%, 휴대용 게임기 +8%.
  - 2단계 위(예: 256GB→1TB)는 배수를 두 번 곱합니다(1.09² = 1.188).
- 출고가(MSRP) 쪽은 `index.html`의 `CAPS` 표에 기종별 용량 가격을 두고, 공식 가격표로 확인한 기종은 `basis:"공식"`, 상위 용량만 표준 단차로 계산한 기종은 `basis:"일부추정"`/`"표준"`으로 표시합니다.
- 실측값이 없는 기종의 추정 곡선은 **선택한 용량의 출고가**에 잔존율을 곱하므로 용량을 바꾸면 함께 움직입니다.

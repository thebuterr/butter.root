# BUTER(부터) 쇼핑몰 시안 A — 매거진 컨셉

> 정리일: 2026-12-11 · 작업 기간: 2026-12-09 ~ 12-10 · 작성: GospelFix
> Figma 파일: https://www.figma.com/design/o6F6q1Alm8d3gYhaYjRV2V/

## 1. 컨셉
- **한 줄 정의:** 스토리 중심 매거진형. 브랜드 이야기를 "읽히게" 하는 에디토리얼 레이아웃.
- **레퍼런스:** https://elitedesigns.ch (섹션마다 `(01)` 번호 라벨 + 큰 세리프 제목 반복)
- **톤:** 아이보리·블랙 모노톤 + 포인트 컬러 크라프트 브라운 1개
- **브랜드 에센스(초안, 고객사 확인 필요):** Editorial · Quiet · Crafted

## 2. Figma 노드 위치
| 화면 | 노드 ID | 링크 |
|---|---|---|
| 메인 데스크톱 (1920) | 314:3 | [열기](https://www.figma.com/design/o6F6q1Alm8d3gYhaYjRV2V/?node-id=314-3) |
| 메인 모바일 (390) | 319:2 | [열기](https://www.figma.com/design/o6F6q1Alm8d3gYhaYjRV2V/?node-id=319-2) |
| 메인 Shop 섹션 (데스크톱 / 모바일) | 317:47 / 319:44 | [PC](https://www.figma.com/design/o6F6q1Alm8d3gYhaYjRV2V/?node-id=317-47) · [MO](https://www.figma.com/design/o6F6q1Alm8d3gYhaYjRV2V/?node-id=319-44) |
| 상세 데스크톱 (B와 동일 레이아웃, 12/11 재구성) | 409:58 | [열기](https://www.figma.com/design/o6F6q1Alm8d3gYhaYjRV2V/?node-id=409-58) |
| 상세 데스크톱 — 이전 레이아웃(세로 스택, 보존) | 329:2 | [열기](https://www.figma.com/design/o6F6q1Alm8d3gYhaYjRV2V/?node-id=329-2) |
| 상세 모바일 (B와 동일 레이아웃, 12/11 재구성) | 416:44 | [열기](https://www.figma.com/design/o6F6q1Alm8d3gYhaYjRV2V/?node-id=416-44) |
| 상세 모바일 — 이전 레이아웃(보존) | 329:112 | [열기](https://www.figma.com/design/o6F6q1Alm8d3gYhaYjRV2V/?node-id=329-112) |
| 모바일 구매 옵션 바텀시트 | 337:28 | [열기](https://www.figma.com/design/o6F6q1Alm8d3gYhaYjRV2V/?node-id=337-28) |
| Brand Identity Guide | 327:21 | [열기](https://www.figma.com/design/o6F6q1Alm8d3gYhaYjRV2V/?node-id=327-21) |
| 가이드 05 Grid & Spacing | 366:2 | [열기](https://www.figma.com/design/o6F6q1Alm8d3gYhaYjRV2V/?node-id=366-2) |
| 컴포넌트 — Header/PC | 406:2 | [열기](https://www.figma.com/design/o6F6q1Alm8d3gYhaYjRV2V/?node-id=406-2) |
| 컴포넌트 — Header/Mobile | 406:5 | [열기](https://www.figma.com/design/o6F6q1Alm8d3gYhaYjRV2V/?node-id=406-5) |
| 컴포넌트 — Footer/PC | 406:8 | [열기](https://www.figma.com/design/o6F6q1Alm8d3gYhaYjRV2V/?node-id=406-8) |
| 컴포넌트 — Footer/Mobile | 406:11 | [열기](https://www.figma.com/design/o6F6q1Alm8d3gYhaYjRV2V/?node-id=406-11) |
| 컴포넌트 — Card/Product | 406:14 | [열기](https://www.figma.com/design/o6F6q1Alm8d3gYhaYjRV2V/?node-id=406-14) |

## 3. 디자인 토큰
### 컬러
| 이름 | HEX | 용도 |
|---|---|---|
| Ink | `#111111` | 텍스트, 로고, 다크 배경 |
| Ivory | `#F3F0E8` | 기본 배경 |
| Beige | `#EAE4D8` | 보조 배경 |
| Kraft (포인트) | `#A67C52` | 포인트, "확정 필요" 표시 |
| N Pay Green | `#03C75A` | N Pay 버튼 placeholder |

Figma Paint/Text 스타일: `BUTER/*` (컬러 7개, 텍스트 12개)

### 타이포그래피
- 영문 헤드라인: **Instrument Serif**
- 국문 제목·본문: **Noto Sans KR** (12/10 결정, 굵기 유지)
- UI: **Inter**
- 로고: 원본 "BUTER." 세리프 워드마크 (투명 PNG 변환 사용)

### 그리드 & 간격
| | 컬럼 | 거터 | 마진 |
|---|---|---|---|
| 데스크톱 1920 | 12 | 16 | 120 |
| 모바일 390 | 4 | 16 | 24 |

- 간격 스케일(8 기준): 4 · 8 · 16 · 24 · 32 · 48 · 64 · 80 · 120 · 160
- 태블릿(768~1279)은 시안 없음, 가이드에 권장값만 표기

## 4. 섹션 구성
### 메인
1. **Hero** — "BEAUTY BEGINS WITH ME.", 좌상단 BUTER. 로고, 우하단 서브카피 + SHOP THE CAPE
2. **Editor's Note** — "미용실에서 가장 먼저 입는 옷…"
3. **Collaboration** — 백운진 × 페이우
4. **Material** — 와샤 텍스처 폴리 원단
5. **Shop "The Collection"** — 세로형 카드(+ 담기 버튼, 상품명·가격만), 데스크톱 4열 캐러셀 + 진행 바, 모바일 2.5장 가로 스크롤 + 진행 바, 아래 단체 주문 배너
6. **Package** — 크라프트 박스
7. **Slogan** — "아름다움의 시작은 나부터, BUTER."
8. **Footer**

### 상세 (마리떼 상세 구조 참고)
- **데스크톱(12/11~, 409:58):** 시안 B 상세 PC와 같은 구조 — 좌 슬라이드 갤러리(1250, 2장 노출·화살표) + 우 정보 패널(670: 헤드 → 옵션 가로 2행 → 아코디언 → 수량·합계·장바구니/바로 구매/단체 주문/N Pay) → 관련 상품(카드 2장) → 리뷰. 색·폰트·그리드(12/16/120)·헤더·푸터·카드는 A 것을 사용(브레드크럼은 숨김). 아래는 이전(세로 스택) 구조로 `329:2`에 보존
- **데스크톱(이전, 329:2):** 좌측 이미지 세로 스택 + 우측 고정 정보 (상품명 → 가격 → 컬러 → 사이즈 → 수량·합계 → 장바구니/바로 구매/N Pay → DESCRIPTION·SIZE·FABRIC & CARE·SHIPPING 아코디언) → 리뷰
- **모바일(12/11~, 416:44):** 시안 B 상세 모바일과 같은 구조 — 슬라이드(390×666, 화살표·카운터) → 정보(상품명·가격 → 아코디언 → 구매하기·단체 주문 버튼) → 관련 상품(가로 카드, 오른쪽 빈 섬네일이 살짝 보임) → 리뷰 → 푸터. 색·폰트·그리드(4/16/24)·헤더·푸터는 A 것. 옵션은 바텀시트(337:28)에서 선택, 하단 고정 구매 바는 숨김. 이전 구조는 `329:112`에 보존
- **모바일(이전, 329:112):** 사진 슬라이드(1/5) → 상품명·가격 → 아코디언 → 리뷰. 옵션은 페이지에 노출하지 않고 바텀시트에서만 선택
- **바텀시트(337:28):** 썸네일·가격 → COLOR(흰 원형 스와치 "White") · SIZE(FREE 칩) → 수량 → 총액 → 장바구니 / 바로 구매 / N Pay
- **하단 고정 구매하기 바:** "Floating Buy Bar" 레이어로 **숨김 처리**(삭제 아님, 켜면 프로토타입 연결 복구)

### 헤더·푸터 (컴포넌트)
- Header/PC, Header/Mobile — Theme=Light(아이보리 배경·블랙 로고) / Dark(투명·화이트 로고)
- 메뉴: **Shop · Cart** 두 개만 (Story·Journal 제외, 모바일 햄버거 없음)
- Footer/PC, Footer/Mobile — 로고, 메뉴 3열, 사업자 정보, 저작권
- 메인=다크 헤더, 상세=라이트 헤더, 모두 인스턴스로 연결
- 상품 카드: Card/Product 컴포넌트
- 위 5개는 12/11 한 프레임(`Layout Components` 341:51)에서 컴포넌트별 `Component — 이름` 프레임으로 분리(프레임 안에 이름·크기·노드 표기). 컴포넌트 노드 ID(341:61·341:70·341:71·341:86·346:108)는 그대로

## 5. 결정 이력 (요약)
- 12/09 메인 데스크톱·모바일 초안
- 12/10 국문 폰트 Noto Sans KR 통일 / 메뉴 Shop·Cart 단순화 / "— Hair Cutting Cape, Seoul" 문구 삭제
- 12/10 브랜드 가이드북 제작 → 상세페이지 초안 → 마리떼 구조로 재작업
- 12/10 상품정보/리뷰 탭 삭제, 선물하기 삭제, 모바일 옵션 바텀시트화, 구매 바 숨김
- 12/10 헤더·푸터 컴포넌트 분리, Shop 섹션 상품 리스트(캐러셀)로 변경
- 12/10 "살롱" 표현 제거 → 국문 "단체 주문"/"미용실", 영문 "Group Order" (영문 태그라인 "…in the salon."은 유지)
- 12/10 가이드북에 Grid & Spacing 추가, 시안 4개 프레임에 레이아웃 그리드 적용
- 12/11 메인 PC 상단(히어로)을 그리드 마진 120에 정렬: 헤더 로고 x=120·Cart 우측 1800(`Header/PC` 341:61 Light·Dark, 상세 PC 헤더도 함께 변경), 히어로 헤드라인·서브카피·CTA 우측 끝 1800, ISSUE 01 문구 x=120 (기존 96/1824)

- 12/11 상세 PC를 B 상세 PC와 동일한 레이아웃으로 재구성(새 프레임 409:58, 이전 세로 스택은 `329:2`로 보존·이동). 상세 PC 관련 라벨은 "관련 상품"(B와 동일)

- 12/11 상세 모바일도 B 상세 모바일과 동일한 레이아웃으로 재구성(새 프레임 416:44, 이전 구조는 `329:112`로 보존·아래로 이동). 상품명은 A 세리프(Instrument Serif) 한 글꼴

- 12/11 상세 모바일(416:44) 구매 버튼 ↔ 관련 상품 간격 128 → 56 (Info 아래 48→24, Related 위 80→32)

## 6. 미정 / 확인 필요
- [ ] 가격 (현재 ₩000,000 placeholder)
- [ ] 사업자번호 (푸터)
- [ ] 사이즈 실측 (현재 Free)
- [ ] 세탁법, 배송·교환 정책 (상세에 "확정 필요" 표시)
- [ ] N Pay 실제 연동 여부 (연동 시 네이버 공식 버튼 사용)
- [ ] 단체 주문 조건·견적 방식
- [ ] 드라이보 촬영컷 (현재 빈 자리) / 제품 단독컷(누끼·플랫레이) 추가 촬영
- [ ] Shop 4번째 "(예시) 추가 상품 자리" 카드 정리
- [ ] 브랜드 에센스 키워드·사진 가이드 문구 대표님 확인
- [ ] Shop 버튼 프로토타입 연결 (추천: 커트보 상세 또는 Shop 섹션 스크롤)
- [ ] 모바일 상세 마진 20 → 24 정리
- [ ] 메인 시안 노드를 BUTER/* 스타일에 연결

## 7. 참고
- 사용자 Figma는 Starter 플랜이라 MCP 호출 한도에 자주 걸림
- 상품: 커트보, 드라이보 / 판매: 단품·세트(커트보+드라이보)·단체 주문(별도 페이지)

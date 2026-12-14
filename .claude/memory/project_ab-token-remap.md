---
name: project-ab-token-remap
description: B 시안 프레임을 복제해 A 토큰으로 바꾸는 매핑표(색·텍스트 스타일·그리드) — A 상세를 B 레이아웃으로 재구성할 때 쓴 방법
metadata:
  type: project
---

A 상세(PC 409:58, 모바일 416:44)는 B 상세(375:311 / 376:349)를 복제한 뒤 아래대로 치환해 만들었다. 이후 B 쪽 변경을 A에 따라 반영할 때 같은 방법을 쓴다.

- Paint: Ink→Ink, Graphite/Stone→Gray, Mist→Line, Fog→Beige, White→White. 페이지 배경 Ivory.
- Text: Label→Eyebrow, Button→Button, KR Body S/Price/Caption→Body M, KR Product→Body L, 헤드라인→Instrument Serif(스타일 없이).
- 헤더·푸터·카드는 A 컴포넌트(406:*) 인스턴스로 교체.
- 그리드는 섞지 않는다: A 데스크톱 12/16/120, 모바일 4/16/24 · B 데스크톱 12/24/240, 모바일 4/10/20.
- 상품명 폰트: A는 Instrument Serif, B는 Inter Regular (PC·모바일·시트 모두 통일).

**Why:** A·B를 동일 구조로 유지하되 각자 브랜드 토큰을 지켜야 한다는 사용자 요구.
**How to apply:** B 레이아웃 변경 요청이 오면 A에도 같은 변경이 필요한지 먼저 확인한다. 관련: [[feedback-preserve-replaced-frames]]

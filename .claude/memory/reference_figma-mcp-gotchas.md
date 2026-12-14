---
name: reference-figma-mcp-gotchas
description: 이 파일에서 Figma MCP(use_figma) 작업 중 겪은 함정 모음 — 미지원 API, swapComponent 오버라이드, 혼합 폰트, 스크린샷 다운로드
metadata:
  type: reference
---

Figma 파일 `o6F6q1Alm8d3gYhaYjRV2V` 작업 시 확인된 동작:

- `loadAllPagesAsync`, `setPluginData` 미지원 → `getNodeByIdAsync` 사용.
- `layoutSizingHorizontal/Vertical`의 FILL/HUG는 `appendChild` 이후에만 적용. 숨김 자식은 재레이아웃이 안 될 수 있어 직접 resize (A 모바일 숨김 자식 350→342).
- `swapComponent`는 기존 오버라이드(흰 이미지 fill, 텍스트)를 유지 → 교체 후 재확인 (Card/Product 이미지 자리는 Beige로 재설정).
- 혼합 폰트 텍스트는 노드 전체 `fontName` 설정이 안 먹음 → `getStyledTextSegments`로 확인 후 `setRangeFontName(0, len, …)`.
- Pretendard는 로드 불가. 국문 텍스트 변경 순서: 로드된 폰트(Inter Regular) 지정 → `characters` → `setTextStyleIdAsync`. B 한글의 Pretendard 교체는 사용자가 수동으로 한다. `KR Body`/`KR Caption`은 아직 Noto Sans KR.
- 컴포넌트를 새 프레임으로 옮겨도 노드 ID·인스턴스 링크 유지.
- `get_screenshot`은 URL을 반환 → curl로 스크래치패드에 받아 Read. PIL 없음(이미지 분할 불가, 하위 노드를 따로 스크린샷).
- 트랜잭션 방식이라 한 호출이 실패하면 전부 롤백. Starter 플랜이라 호출 한도 주의(묶어서 호출).

관련: [[feedback-figma-target-page]]

---
name: feedback-figma-target-page
description: use_figma 호출 시 figma.currentPage가 #Cover라서 새 프레임이 엉뚱한 페이지에 생긴다 — 항상 초안 페이지 313:41을 명시
metadata:
  type: feedback
---

새 프레임·컴포넌트를 만들 때는 `figma.currentPage`를 믿지 말고 `await figma.getNodeByIdAsync('313:41')`(초안 페이지)에 `appendChild`한다. 페이지 ID: `#Cover` 313:40, `초안` 313:41.

**Why:** A 컴포넌트 프레임을 분리했을 때 `#Cover`에 생성돼, 사용자가 "시안 A 컴포넌트가 다 어디 갔어?"라고 되물었다. 같은 좌표로 `초안`에 되돌려 해결.
**How to apply:** `use_figma`로 노드를 생성/이동하는 모든 호출. 작업 후 대상 페이지에 있는지 확인한다. 뮤테이션 호출에는 `create_session`(파라미터 `description`)의 sessionId와 `skillNames: "resource:figma-use,resource:figma-generate-design"`이 필요하다. 관련: [[reference-figma-mcp-gotchas]]

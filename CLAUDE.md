# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 개요

BUTER(부터) — 헤어디자이너가 만든 미용 커트보 브랜드의 쇼핑몰. GospelFix가 작업 중이다.
- 상품: 커트보, 드라이보(촬영 전, "SOON")
- 판매 형태: 단품 · 세트(커트보+드라이보) · 단체 주문(별도 페이지)

## 현재 상태: 디자인 단계 (코드 없음)

아직 애플리케이션 코드·패키지·빌드/테스트 명령이 없다. 작업은 Figma 시안 제작과 정리가 중심이다.
`GOSPELFIX.md`(아래 import)의 `frontend/`, `admin/`, `lib/supabase/` 같은 경로는 GospelFix 공통 개발 철학 기준이며, 이 저장소에는 아직 존재하지 않는다. 개발이 시작되면 이 섹션에 실제 명령을 추가한다.

## 디자인 시안

시안 문서: `.claude/plans/시안/` — Figma 노드 ID, 디자인 토큰, 섹션 구성, 결정 이력, 미정 항목은 모두 여기 있다. UI·Figma 작업 전에 해당 문서를 먼저 읽는다.

| | 시안 A (`시안A.md`) | 시안 B (`시안B.md`) |
|---|---|---|
| 방향 | 매거진/스토리형 | 구매 전환형 커머스 |
| 톤 | 아이보리·블랙 + 크라프트 브라운 | 쿨그레이 모노톤 |
| 국문 폰트 | Noto Sans KR | Pretendard |
| Figma 스타일 | `BUTER/*` | `BUTER B/*` |
| 상세페이지 | 있음 | 없음 |

- 두 시안은 그리드 수치가 다르다(A: 12col/16/120, B: 12col/24/240). 한쪽 값을 다른 쪽에 섞지 않는다.
- B는 헤더·푸터·아이콘을 A의 Layout Components(341:*)·`Icon/*` 인스턴스로 재사용한다.

## Figma 작업 시 주의

- 파일: https://www.figma.com/design/o6F6q1Alm8d3gYhaYjRV2V/
- 사용자 Figma는 Starter 플랜이라 MCP 호출 한도에 자주 걸린다. 호출을 묶고, 같은 노드를 반복 조회하지 않는다.
- Figma MCP에는 Pretendard가 없어 Claude가 넣는 한글은 Noto Sans KR로 들어간다. B 시안 한글은 Local styles(`BUTER B/KR *`) 폰트 변경 또는 Font Replacer 플러그인으로 교체해야 한다.
- 카피 규칙: "살롱" 대신 국문 "단체 주문"/"미용실", 영문 "Group Order" (A의 영문 태그라인 "…in the salon."만 예외).
- 숨김 처리된 레이어(예: A 상세의 "Floating Buy Bar")는 삭제하지 않는다.

## 저장소 설정

- `settings.json`: 기본 권한 모드 `plan`, 계획 파일은 `.claude/plans/`에 저장된다(시안 문서는 `plans/시안/` 하위 폴더로 분리).

@.claude/GOSPELFIX.md

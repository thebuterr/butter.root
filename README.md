# BUTER (부터)

헤어디자이너가 만든 미용 커트보 브랜드 **BUTER(부터)** 의 쇼핑몰. [GospelFix](https://github.com/younhoso)가 디자인과 카페24 스킨 구현을 맡고 있다.

## 프로젝트 정의

| 항목 | 내용 |
|---|---|
| 브랜드 | BUTER(부터) — 미용 커트보 브랜드 |
| 플랫폼 | 카페24 쇼핑몰 (디자인 스킨 `skin1`) |
| 상품 | 커트보, 드라이보(촬영 전, "SOON") |
| 판매 형태 | 단품 · 세트(커트보+드라이보) · 단체 주문(별도 페이지) |
| 주요 고객 | 헤어디자이너, 미용실 |
| 현재 단계 | 디자인 시안 제작 중. 스킨 파일은 카페24 기본 스킨 기반으로 추가된 상태 |

## 디자인 시안

시안은 Figma에서 두 방향으로 진행 중이며, 상세 문서는 `.claude/plans/시안/`에 있다.

| | 시안 A (`시안A.md`) | 시안 B (`시안B.md`) |
|---|---|---|
| 방향 | 매거진/스토리형 | 구매 전환형 커머스 |
| 톤 | 아이보리·블랙 + 크라프트 브라운 | 쿨그레이 모노톤 |
| 국문 폰트 | Noto Sans KR | Pretendard |
| Figma 스타일 | `BUTER/*` | `BUTER B/*` |

Figma 파일: https://www.figma.com/design/o6F6q1Alm8d3gYhaYjRV2V/

- 두 시안의 그리드 수치는 다르다(A: 12col/16/120, B: 12col/24/240). 한쪽 값을 다른 쪽에 섞지 않는다.
- 카피 규칙: "살롱" 대신 국문 "단체 주문"/"미용실", 영문 "Group Order".

## 저장소 구조

```
.
├── skin1/            카페24 디자인 스킨 (index.html, css, js, product, order, board, member …)
├── .claude/          Claude Code 설정, 메모리, 개발 철학(GOSPELFIX.md)
│   └── plans/시안/    디자인 시안 문서 (시안A.md, 시안B.md)
├── CLAUDE.md         Claude Code 작업 지침
└── README.md
```

## 개발

별도의 빌드·테스트 명령은 없다. `skin1/`의 파일을 수정한 뒤 카페24 서버에 업로드(SFTP)해서 확인한다. 업로드 설정(`.vscode/sftp.json`)은 인증 정보가 있어 저장소에서 추적하지 않는다.

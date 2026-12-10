# heeun-skills

Claude Code용 TDD 개발 스킬 모음입니다.

## 설치

Claude Code에서 아래 명령을 실행합니다.

```
/plugin marketplace add heeun98/heeun-skills
/plugin install heeun@heeun-skills
```

## 포함된 스킬

### tdd

요구사항을 기반으로 설계부터 구현까지 TDD 전 과정을 지원합니다.

| 명령 | 동작 |
| --- | --- |
| `/heeun:tdd design` | `docs/requirement.md`의 요구사항을 읽고 Object Graph를 설계해 `docs/object-graph.md`에 작성 |
| `/heeun:tdd start` | 요구사항과 Object Graph를 기반으로 `docs/todo.md`에 구현할 기능 목록 생성 |
| `/heeun:tdd go` | 기능 목록 순서대로 TDD 사이클(Red-Green-Refactor)로 기능 하나씩 구현 |
| `/heeun:tdd go all` | `docs/todo.md`의 묶음(`##` 섹션) 단위로 한 번에 구현 |

#### 프로젝트에 필요한 파일

| 파일 | 용도 | 필수 여부 |
| --- | --- | --- |
| `docs/requirement.md` | 구현할 요구사항 | 필수 (design, start) |
| `docs/domain-rule.md` | 객체 설계·구현 시 지킬 규칙 | 선택 |
| `docs/test-rule.md` | 테스트 작성 시 지킬 규칙 | 선택 |

규칙 파일이 없으면 스킬의 일반 원칙으로 진행하고, 있으면 그 규칙이 우선 적용됩니다.

## 업데이트

```
/plugin marketplace update heeun-skills
```
# homesetting

클라우드 Claude Code 세션에서 쓸 스킬 모음입니다.
`.claude/skills/` 아래 스킬은 이 저장소로 여는 세션에서 자동으로 로드됩니다.

## 포함된 스킬 (32개)

| 출처 | 커밋 | 스킬 |
|---|---|---|
| [anthropics/skills](https://github.com/anthropics/skills) (Apache 2.0) | `c82f95b` | frontend-design, webapp-testing, mcp-builder, doc-coauthoring |
| [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | `8304034` | security-audit |
| [mattpocock/skills](https://github.com/mattpocock/skills) | `0cf239c` | engineering/ 및 productivity/ 전체 (27개) |

## 원본과 달라진 점
- `matt-code-review`: 원본 이름은 `code-review`. 기본 제공 `/code-review`와 겹쳐서 이름을 바꿈.
- 제외: `git-guardrails-claude-code`(git push를 막음), mattpocock `in-progress/`(작성 중), cloudflare `bench/`(성능 측정용).
- 라이선스 원문은 `.claude/skill-licenses/` 참고.

## 업데이트 방법
원본 저장소의 해당 폴더를 다시 받아 같은 경로에 덮어쓴 뒤, 위 표의 커밋 값을 갱신합니다.

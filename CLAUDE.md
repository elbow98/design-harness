# 디자인 하네스 (v1)

이 폴더는 디자인 하네스다. 작업 규칙은 아래 두 파일에 있다. `@` 줄은 Claude Code가 자동으로 불러오고, 자동으로 불러오지 않는 도구에서는 직접 읽고 따른다:

@Rules.md
@Design.md

- 스킬: `skills/explore` (변형 탐색), `skills/critique` (디자인 리뷰), `skills/brand` (브랜드·테마), `skills/wrap-session` (세션 마무리·학습 누적) — `.claude/skills`로 연결됨
- 스크립트: `scripts/new.sh` · `serve.sh` · `index.sh` · `verify.sh`(= `check.sh` → `slop.sh` → `shot.sh`) · `diff.sh` · `tokens/`(build · ramp · check_theme)

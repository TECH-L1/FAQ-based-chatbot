# CONTRIBUTING

## 원칙
- `main`은 항상 동작하는 상태를 유지하고, 직접 push하지 않고 PR로만 합친다.
- 브랜치는 짧게(1~3일) 쓰고, PR은 **Squash merge**로 합친 뒤 브랜치를 삭제한다.
- 영상, 모델, 데이터셋 같은 대용량 파일과 `.env`, 키, 토큰은 커밋하지 않는다.

## 브랜치 이름
| 접두어 | 용도 | 예시 |
|---|---|---|
| `feat/` | 새 기능, 알고리즘 | `feat/track-continuity-term` |
| `fix/` | 버그 수정 | `fix/imu-timestamp-rollover` |
| `exp/` | 일회성 실험 | `exp/2026-12-adaptive-r` |
| `docs/` | 문서 | `docs/dataset-layout` |
| `chore/` | 설정, 정리 | `chore/repo-hygiene` |

## 커밋 메시지 (Conventional Commits)
```
<type>(<scope>): <명령형 요약, 50자 이내>

(필요하면) 왜 바꿨는지
```
`type`은 `feat`, `fix`, `docs`, `refactor`, `test`, `chore` 중 하나를 쓴다.

## 작업 흐름
```bash
git switch main && git pull
git switch -c feat/<짧은-설명>
# 작업 후
git add -p && git commit
git push -u origin HEAD
# GitHub에서 PR 생성 -> CI 통과 -> Squash merge
```

## 로컬 검사 (권장)
```bash
pip install pre-commit
pre-commit install
```
커밋할 때마다 시크릿 검사(gitleaks)와 대용량 파일 검사가 자동으로 실행된다.

## 재현성
- 논문 제출, 학회 발표, 주요 결과 시점에는 태그를 남긴다.
  `git tag -a <이름> -m "<설명>" && git push origin <이름>`
- 결과 표/그림이 어느 커밋에서 나왔는지 문서에 해시를 기록한다.

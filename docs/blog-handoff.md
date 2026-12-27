# 블로그 인수인계 문서

이 문서는 블로그 작업을 다른 세션이나 다른 사람이 이어서 할 수 있도록 상태와 절차를 정리한 것입니다. `docs/` 폴더는 `_config.yml`의 `exclude`에 있어서 사이트로 빌드되지 않습니다.

마지막 갱신: 2026-12-27

## 1. 현재 상태 한눈에 보기

| 항목 | 위치 | 상태 |
|---|---|---|
| exp-debug 시리즈 1~3편 | `master` `_posts/exp-debug/` | 발행됨 |
| Supabase 비교 글 | `master` `_posts/database/2026-12-16-supabase-db-비교.md` (커밋 `177fd29`) | 발행됨(master에 있음). 블로그 노출은 빌드 수정 뒤에 확인 필요 |
| 빌드 실패 수정 | `master` 커밋 `533b879` (`Gemfile`에 `bigdecimal` 추가) | 반영됨. 최근 Pages 빌드 `success` 확인 |
| AI SDLC 글 | 브랜치 `claude/ai-sdlc-draft-1797899706`, `_posts/ai/2026-12-22-ai-sdlc-생산성-사례.md` | 발행 준비 상태. master에는 없음 |
| 원문 대조 결과 | 같은 브랜치 커밋 `d9c1535`, `6e4370a` | Airbnb, Google 2편, Uber, METR 대조 완료. Morgan Stanley, GitHub, DORA 미대조 |
| 화면용 페이지 | https://claude.ai/artifact/9uS4cPZ28nfW8zFAQ6cbxf | 수정 전 내용. 다시 맞추지 않음 |

Supabase 글은 `master`에 있지만, 이전에 Pages 빌드가 실패해서 블로그에 안 보였습니다. 원인은 `Gemfile`에 `bigdecimal`이 없던 것이었고, `533b879`에서 고쳤습니다.

## 2. 발행 절차

글을 발행하는 순서입니다.

1. **초안 작성:** `_drafts/`에 파일을 둡니다. 이 폴더는 사이트에 올라가지 않습니다.
2. **발행 파일로 이동:** 카테고리 폴더 아래 날짜를 붙여서 옮깁니다. 예: `_posts/database/2026-12-16-supabase-db-비교.md`, `_posts/ai/2026-12-22-ai-sdlc-생산성-사례.md`. `git mv`를 쓰면 기록이 남습니다.
3. **front matter 확인:** 아래 템플릿 형식을 맞춥니다.
4. **브랜치에 커밋, push:** 작업 브랜치에 커밋합니다.
5. **master 병합:** GitHub Pages는 `master`에 push될 때 빌드됩니다(`.github/workflows/pages-deploy.yml`). 병합은 사용자에게 확인받고 진행합니다.
6. **빌드 확인:** 아래 명령으로 최신 실행이 `success`인지 봅니다.

```bash
gh api "repos/lights93/lights93.github.io/actions/runs?branch=master&per_page=1" \
  --jq '.workflow_runs[0] | "\(.head_sha[0:7]) \(.conclusion)"'
```

실패하면 로그에서 실패한 단계를 찾습니다. 이번에는 `cannot load such file -- bigdecimal`이 원인이었습니다.

### front matter 템플릿

```yaml
---
title: "글 제목"
date: YYYY-MM-DD
excerpt: "한 줄 요약"
categories:
  - 카테고리
tags:
  - 태그1
  - 태그2
---
```

기존 카테고리: `AI`, `Database`, `exp-debug`, `Architecture`, `microservice`, `object`, `java`, `spring` 등. 새 카테고리를 만들면 폴더도 같이 만듭니다.

퍼머링크는 `/posts/:title/`입니다. 파일명 뒤쪽 slug가 주소가 되므로 파일명을 정할 때 신경 씁니다.

## 3. 글 작성 원칙

- **구조:** OREO(결론 → 이유 → 예시 → 결론)를 씁니다. 사용자가 요청했습니다.
- **언어:** 한국어, 존댓말 대신 평서체('~다')를 씁니다. 기존 글 문체에 맞춥니다.
- **경험 글:** `exp-debug` 시리즈는 개인 경험에서 시작합니다. 경험을 지어내지 않습니다. 실제 경험이 없으면 기술 설명 글로 씁니다.
- **수치:** 출처에 원문과 2차 자료를 구분해 표시합니다. 기업 자체 추정치는 "추정", "자체 발표"라고 씁니다. 원문과 대조하지 않은 수치는 "출처 확인 필요"라고 명시합니다.
- **시리즈 안내:** exp-debug 글 끝에는 `{% include exp-debug-series-notice.html %}`를 넣습니다.

## 4. 원문 접근 방법

이 세션의 기본 환경(`Default`)에서는 `airbnb.tech`, `arxiv.org`, `medium.com`, `www.uber.com`, `metr.org`가 프록시에서 403으로 막힙니다.

- 해결: 환경 `lights93.github.io (원문 조회)`(`env_01DaLHpqh3VBpxrPJLBxgAtU`)를 선택하거나, 그 환경에서 새 세션을 엽니다. 이 환경에는 다섯 도메인이 허용되어 있습니다.
- 이미 시작된 세션은 다른 환경으로 옮길 수 없습니다.
- 브라우저 도구(Playwright, Claude in Chrome)는 같은 프록시를 거치므로 같은 방법으로 막힙니다. 우회하지 않습니다.

또 다른 방법은 사용자가 원문 본문을 채팅에 붙여 주는 것입니다.

## 5. 남은 작업

우선순위 순입니다.

1. **AI SDLC 글 원문 대조 마무리:** Morgan Stanley 28만 시간(보도 기반), GitHub 55.8%(원문 대조 전), DORA 2025(요약 보도 기반)를 대조합니다.
2. **master 병합 여부 결정:** 병합 전에 사용자 확인을 받습니다. 병합하면 AI SDLC 글과 이 인수인계 문서가 함께 master로 올라갑니다.
3. **화면용 페이지 갱신:** 위 claude.ai 페이지는 수정 전 내용입니다. 필요하면 최신 `_posts` 내용으로 다시 만듭니다.
4. **Supabase 글 노출 확인:** 블로그 주소에서 실제로 열리는지 사용자가 확인합니다. 제 환경에서는 사이트를 열 수 없습니다.
5. **원문 접근 환경:** 필요할 때만 사용합니다.

## 6. 주의사항

- **master와 브랜치:** 병합은 사용자 확인 후에만 합니다. 브랜치 push는 허용됩니다.
- **force push 금지:** 공유 브랜치에 force push하지 않습니다. 이번에 한 번 있었던 force push는 커밋 메시지 수정 목적이었습니다.
- **Co-Authored-By:** 커밋에는 `Co-Authored-By`와 `Claude-Session` 줄을 붙입니다. 모델 이름은 실제 사용 모델을 씁니다. 이번 세션은 모델 이름 문제로 `Co-Authored-By`를 뺐는데, 다음부터는 맞춥니다.
- **PR:** 사용자가 요청할 때만 만듭니다.
- **환경 변경:** 네트워크 허용 목록 변경은 사용자가 승인해야 합니다.
- **개인정보:** 사용자의 이름, 이메일, 회사 정보는 외부 요청에 넣지 않습니다.

## 7. 관련 커밋

| 커밋 | 브랜치 | 내용 |
|---|---|---|
| `3e7a5c3` | master | exp-debug 3편 발행 |
| `8fcbf68`, `76eeea9`, `7b68111`, `177fd29` | master 및 supabase 브랜치 | Supabase 글 초안과 발행 |
| `533b879` | master | Gemfile에 bigdecimal 추가 |
| `4812990` | AI SDLC 브랜치 | 사례별 작동 방법 섹션 추가 |
| `b5d6535` | AI SDLC 브랜치 | `_posts/ai`로 이동(발행 준비) |
| `d9c1535` | AI SDLC 브랜치 | 수치 검증 반영 |
| `6e4370a` | AI SDLC 브랜치 | 원문 대조 결과 반영(세션에서 작성) |

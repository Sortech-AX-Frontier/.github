# 개발팀 오픈소스 스킬 가이드

팀 공통 도구로 Vercel의 `skills` CLI를 사용한다. CLI는 스킬을 검색·설치·관리하며, 같은 저장소의 `find-skills`는 에이전트가 작업에 맞는 스킬을 찾도록 돕는다. [vercel-labs/skills · MIT](https://github.com/vercel-labs/skills)

| 스킬 | 언제 사용하는가 | 설치 수¹ | 출처 |
| --- | --- | ---: | --- |
| `find-skills` | 팀에 새 작업이 생겼을 때 관련 스킬 후보와 설치 방법을 찾는다. | 약 450만 | [Vercel · 스킬 상세](https://skills.sh/vercel-labs/skills/find-skills) |
| `systematic-debugging` | 버그를 재현했지만 원인이 불분명할 때 쓴다. 관찰 결과에서 가설을 세우고, 그 가설을 확인할 수 있는 최소 테스트를 고른다. | 약 34.9만 | [원본 지침](https://github.com/obra/superpowers/blob/main/skills/systematic-debugging/SKILL.md) · [스킬 상세](https://skills.sh/obra/superpowers/systematic-debugging) |
| `verification-before-completion` | PR에 ‘수정 완료’나 ‘테스트 통과’라고 쓰기 전에 쓴다. 주장을 확인할 검사를 실행하고 현재 변경 사항에 대한 결과를 읽는다. | 약 29.1만 | [원본 지침](https://github.com/obra/superpowers/blob/main/skills/verification-before-completion/SKILL.md) · [스킬 상세](https://skills.sh/obra/superpowers/verification-before-completion) |

¹ 설치 수는 작성 시점의 skills.sh 표시값을 반올림했다. 추가 추천 두 가지는 MIT 라이선스의 [obra/superpowers](https://github.com/obra/superpowers)에서 제공한다.

## 프로젝트에 설치하기

Node.js와 `npx`를 사용할 수 있는 환경에서 저장소 루트로 이동한다. 사용할 스킬의 설치 명령을 실행하고 팀에서 사용하는 에이전트를 선택한다.

~~~bash
npx skills add vercel-labs/skills --skill find-skills
npx skills add obra/superpowers --skill systematic-debugging
npx skills add obra/superpowers --skill verification-before-completion
~~~

설치된 스킬은 `npx skills list`로 확인한다. 팀에 도입할 때는 생성된 프로젝트 파일을 PR에 포함해 팀원이 같은 스킬 지침을 검토하고 공유할 수 있게 한다. [CLI 사용법](https://github.com/vercel-labs/skills/blob/main/docs/commands.md)

## 팀 협업에 쓸 수 있는 후보

2026년 12월 1일 조사 기준이다. 지금 팀에는 큰 기능을 함께 나눌 때 쓰는 `to-tickets`와 PR 작성자가 리뷰 의견을 검토할 때 쓰는 `receiving-code-review`를 먼저 추천한다.

| 작업 | 후보 | 팀에서 써볼 방법 | 도입 조건 |
| --- | --- | --- | --- |
| 기능 요청 구체화 | [to-questionnaire](https://github.com/mattpocock/skills/blob/main/skills/productivity/to-questionnaire/SKILL.md) | “만료된 초대를 누가 다시 보낼 수 있나요?”처럼 결정권자가 답해야 하는 질문을 모은다. 기획 담당자가 비동기로 답하면 합의한 내용을 이슈의 완료 조건에 옮긴다. | 로컬 Markdown 파일을 생성한다. 팀원이 이를 공유할 채널을 선택한다. |
| 이슈 분할 | [to-tickets](https://github.com/mattpocock/skills/blob/main/skills/engineering/to-tickets/SKILL.md) | 큰 기능을 각각 시연할 수 있는 이슈로 나누고 선행 작업을 표시한다. 예를 들어 ‘만료 안내 표시’와 ‘사용자가 새 초대 요청’을 나눠 담당자가 각자의 완료 조건을 검증할 수 있다. | 저장소별로 이슈 추적 방식을 설정한다. 로컬 초안부터 쓸 수 있고, GitHub에 등록하려면 이슈 생성 권한이 필요하다. |
| 리뷰 의견 반영 | [receiving-code-review](https://github.com/obra/superpowers/blob/main/skills/receiving-code-review/SKILL.md) | PR 작성자가 리뷰 의견을 코드·테스트와 대조한다. 제안을 반영했다면 바뀐 동작과 테스트 결과를, 다르게 판단했다면 그 근거를 같은 리뷰 대화에 남긴다. | 리뷰 의견을 에이전트에 전달하면 로컬에서 시작할 수 있다. |
| 리뷰 요청 확인 | [gh-dash](https://github.com/dlvhdr/gh-dash) | 팀 저장소가 여러 개면 `is:open review-requested:@me` 필터로 내가 검토할 PR을 한 화면에 모은다. 자주 쓰는 검색 조건은 팀원끼리 공유할 수 있다. | 각 팀원이 GitHub CLI로 로그인한다. 조회 범위는 계정의 저장소 접근 권한을 따른다. |
| 반복되는 린트 피드백 | [reviewdog](https://github.com/reviewdog/reviewdog) | CI에서 실행한 린터의 경고를 PR의 변경 줄에 표시한다. 팀원이 리뷰 때마다 지적하는 규칙 한 가지부터 적용하기 좋다. | CI와 린터가 필요하다. GitHub에서 인라인 리뷰를 게시하려면 워크플로 토큰에 PR 쓰기 권한이 필요하다. [Actions 연동 예시](https://github.com/reviewdog/action-actionlint#required-permissions) |

### 시험 도입

- **리뷰 의견 반영**은 `npx skills add obra/superpowers --skill receiving-code-review`로 시작한다. 다음 PR의 리뷰 의견 한 건에 적용해 작성자가 수정 근거와 검증 결과를 설명할 수 있는지 확인한다. [스킬 상세](https://skills.sh/obra/superpowers/receiving-code-review)
- **이슈 분할**은 `npx skills add mattpocock/skills`에서 `setup-matt-pocock-skills`와 `to-tickets`를 선택한다. 저장소에서 `/setup-matt-pocock-skills`를 한 번 실행한 뒤, 다음 기능 요청에 `/to-tickets`를 사용한다. GitHub에 올릴 때는 팀의 제목 접두사와 완료 조건 양식을 적용한다. [설정 안내](https://github.com/mattpocock/skills#readme) · [스킬 상세](https://skills.sh/mattpocock/skills/to-tickets)
- **비동기 질문지**는 `npx skills add mattpocock/skills --skill to-questionnaire`로 개별 설치할 수 있다. [스킬 상세](https://skills.sh/mattpocock/skills/to-questionnaire)

후보를 배포하는 네 프로젝트는 모두 MIT 라이선스다. [mattpocock/skills](https://github.com/mattpocock/skills/blob/main/LICENSE) · [obra/superpowers](https://github.com/obra/superpowers/blob/main/LICENSE) · [gh-dash](https://github.com/dlvhdr/gh-dash/blob/main/LICENSE.txt) · [reviewdog](https://github.com/reviewdog/reviewdog/blob/master/LICENSE)

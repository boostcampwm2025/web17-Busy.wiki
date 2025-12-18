<h2>PR 작성 규칙</h2>
<ul>
<li><strong>1 이슈 1 PR</strong>을 원칙으로 합니다.</li>
</ul>
<pre><code class="language-markdown">## .github/pull_request_template.md
## 🚀 PR 개요

## 🔗 관련 이슈

Closes #70

## 🔍 작업 내용  

어떤 파일에 어떤 부분을 추가 및 변경했는지 간략히 작성

## ✔ 주요 고민과 해결 과정

## 📝 참고문서, 학습정리(선택)

## 기타
</code></pre>
<h2>이슈 작성 규칙</h2>
<pre><code class="language-markdown">## 🧾 이슈 개요

구현하려는 기능이나 작업의 개요를 간략히 작성해주세요.  
예시) 서버로부터 받은 명령 실행 결과(output)를 순서대로 화면에 렌더링한다.

## 요구사항

## ✅ TODO

수행해야 할 작업을 체크리스트로 작성해주세요.

- [ ] /syscall 요청 응답(output)을 화면에 렌더링
- [ ] ok:false 응답 시 에러 메시지 스타일로 출력
- [ ] output: &quot;CLEAR&quot; 응답 시 출력창 전체 초기화

## 💬 Remarks

관련된 문서, 참고할 PR, 기타 의견 등을 자유롭게 작성해주세요.  
예시) 관련 PR #123, 설계 문서 링크 등
</code></pre>
<h2>커밋 작성 규칙</h2>
<pre><code class="language-markdown">feat: 요약 멘트 #이슈번호

- 추가 설명
</code></pre>

커밋 유형 | 의미
-- | --
feat | 새로운 기능 추가
fix | 버그 수정
docs | 문서 수정
style | 코드 formatting, 세미콜론 누락, 코드 자체의 변경이 없는 경우
refactor | 코드 리팩토링
test | 테스트 코드, 리팩토링 테스트 코드 추가
chore | 패키지 매니저 수정, 그 외 기타 수정 ex) .gitignore
design | CSS 등 사용자 UI 디자인 변경
comment | 필요한 주석 추가 및 변경
rename | 파일 또는 폴더 명을 수정하거나 옮기는 작업만인 경우
remove | 파일을 삭제하는 작업만 수행한 경우
!BREAKING CHANGE | 커다란 API 변경의 경우
!HOTFIX | 급하게 치명적인 버그를 고쳐야 하는 경우

## 리뷰 규칙

- 최소 2명이 리뷰 후 승인했을 시 merge합니다.
- PR을 올린 다음 날 데일리 스크럼 전까지 최대한 확인한 후 모입니다.
- 데일리 스크럼 때 PR 관련 토의를 거친 후 merge합니다.
<!-- notionvc: 69ab349e-a9fb-46be-adf3-259dbaaf3723 -->
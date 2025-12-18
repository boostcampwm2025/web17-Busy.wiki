<h2>branch 전략</h2>
<ul>
<li>
<p>main(배포)</p>
</li>
<li>
<p>dev</p>
<ul>
<li>최대한 기능이 완성됐을 경우에만 main으로 PR을 보냅니다.</li>
</ul>
</li>
<li>
<p>issue</p>
<ul>
<li>이슈 생성 후 연관 브랜치를 생성해 작업합니다.</li>
<li>배포 브랜치에 merge된 후 삭제합니다.</li>
</ul>
<pre><code class="language-jsx">feat/[이슈 번호]-[간단 설명]
</code></pre>
</li>
</ul>

브랜치 유형 | 의미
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


<!-- notionvc: 48f1ce9c-46cc-42b0-bb31-c23e57eafc0c -->
<html>
<p>협업 효율을 높이고 일관된 작업 기록을 남기기 위해 아래와 같은 Git 컨벤션을 따릅니다.</p>
<hr>
<h2>✅ 커밋 메시지 작성 규칙</h2>
<p>커밋 메시지는 다음 형식을 따릅니다:</p>
<blockquote>
<p><code>커밋태그: [BADA-이슈번호] 작업 내용 #이슈번호</code></p>
</blockquote>
<p>예시:</p>
<ul>
<li>Feat: [BADA-1] 엔티티 세팅 #1</li>
<li>Fix: [BADA-101] 잘못된 응답 포맷 수정 #78</li>
<li>Refactor: [BADA-105] 응답 DTO 구조 변경 #80</li>
</ul>
<p><strong>좋은 커밋 메시지는 다음을 만족합니다:</strong></p>
<ul>
<li><em>&quot;무엇&quot;보다 &quot;왜&quot;에 초점을 둔 설명</em>
-&gt; 단순히 &quot;업데이트&quot;, &quot;수정&quot;보다는 <strong>변경의 배경과 목적</strong>을 적어주세요!</li>
<li><em>누가봐도 의미가 전달되는 설명</em>
-&gt; 예: <code>Fix: [BADA-34] 결과 없음 상태에서 로딩 스피너 반복 표시 버그 수정 #33</code></li>
</ul>
<hr>
<h3>📌 커밋 태그 종류</h3>

태그 | 설명
-- | --
Feat | 새로운 기능 추가
Fix | 버그 수정
Refactor | 리팩토링 (기능 변화 없음)
Docs | 문서 또는 주석 작업
Test | 테스트 코드 추가 및 수정
Chore | 기타 작업 (빌드, 설정 등)
Style | CSS / 스타일 수정


<hr>
<h2>⛙ Pull Request (PR) 작성 규칙</h2>
<ul>
<li>PR 제목은 커밋메시지 형식을 따릅니다.
예시: <code>Feat: [BADA-1] Next.js + TypeScript 초기 세팅</code></li>
<li><strong>작은 단위로 PR을 나누세요!</strong>
-&gt; 작은 단위의 PR이 다른 사람이 코드 리뷰 하기가 편합니다.</li>
<li><code>main</code>, <code>develop</code> 브랜치에는 직접 push 하지 않고, PR을 통해서만 병합합니다.</li>
<li>PR은 반드시 코드 리뷰 후 <code>Approve</code>를 받은 뒤 merge 합니다.</li>
</ul>
<hr>
<h2>🛎️ 이슈 작성 규칙</h2>
<ul>
<li>이슈 제목 형식:
<ul>
<li><code>[BADA-이슈번호] [FEAT] 엔티티 세팅 </code></li>
</ul>
</li>
<li>이슈 내용에는 다음을 포함합니다:
<ul>
<li>진행하고 싶은 기능에 대한 설명</li>
<li>기능을 구현하기 위한 세부 작업 목록 (To-do list)</li>
</ul>
</li>
</ul>
<hr>
<h2>🪵 브랜치 네이밍 규칙</h2>
<p>브랜치는 Jira 이슈 번호를 기반으로 생성합니다.</p>
<blockquote>
<p><code>유형/BADA-이슈번호-간결한설명</code></p>
</blockquote>
<ul>
<li>기능 개발: <code>feature/BADA-1-init-entity</code></li>
<li>버그 수정: <code>fix/BADA-108-api-timeout-issue</code></li>
<li>리팩토링: <code>refactor/BADA-120-reduce-duplicated-code</code></li>
<li>기타 작업: <code>chore/BADA-148-eslint-rule-update</code></li>
</ul>
<hr>
<p>팀의 협업 효율을 위해 컨벤션을 잘 지켜주세요!</p>
<!-- notionvc: cfd2c946-1dae-4bc2-b706-067374e0e30e --><!--EndFragment-->
</body>
</html>
## GAMETO Team Rule

### 일반 규칙
- 지각하지 말기
- 화상 미팅 툴, 연락 툴: Discord
- 상시 연락 시간(최소 4시간): 13시~18시
- 필요하면 모두 호출 가능(최대한 상시 연락 중에)

### 개발 관련 규칙
<details>
<summary>1. 칸반보드 , 마일스톤 항목</summary>


- 분류: 공용, FE, BE
- 각 항목: Todo, In Progress, Done
- 본인이 한 일은 본인이 옮기자~!
- 라벨 항목:
  - FE, BE 라벨
  - 각자의 이름: [FE] 신나현 이모지
  - e.g.) (FE) ([FE] 신나현 🥰)
- Milestone: 과감히 생략

</details>

<details>
<summary>2. 이슈 규칙</summary>


- title: [FE feat] 로그인 페이지
- 양식

```
## 만들고자 하는 기능이 무엇인가요?
로그인 기능

## 작업할 브랜치 명
feat/fe-login

## 마감일(힘들면 조정하세요)
1/6
```

- 이슈 관리:
    - 각자 작업시 생성
    - 담당자(Assignee), 라벨(Label), 프로젝트(Project)
    - 본인이 할 일은 본인이 쓰자~!

</details>

<details>
<summary>3. 브랜치 규칙</summary>

- 브랜치 이름 기준: 뒤의 기능 명은 각 포지션 별로 정할 것

<aside>
📌 작업종류/포지션-기능명
e.g.) feat/be-login
</aside>

</details>

<details>
<summary>4. 커밋 규칙</summary>

- [포지션 태그] #이슈번호 내용
- 예시
    
    <aside>
    📌 ‘[FE feat] #1 로그인 기능 구현’
    
    </aside>
    
- 태그 목록
<html>
<body>
<!--StartFragment-->

태그 이름 | 설명
-- | --
[FE or BE feat] | 새로운 기능추가 및 구현관련
[FE or BE fix] | 버그가 생겼을때의 수정
[FE or BE misc] | 간단한 코드수정 [ 기타 ]
[FE or BE design] | CSS및 사용자 UI나 디자인 변경
[FE or BE !BREAKING CHANGE] | 커다란 AP의 변경
[FE or BE !HOTFIX] | 급하게 치명적인 버그를 고쳐야 하는경우
[FE or BE style] | 코드의 포맷 변경이나 세미콜론 누락, 코드수정이 없는경우
[FE or BE refactor] | 코드 리팩토링
[FE or BE comment] | 필요한 주석 추가 및 변경 (삭제는 아님)
[FE or BE docs] | 문서를 수정한 경우
[FE or BE test] | 테스트 코드 추가 및 테스트 리팩토링(프로덕션 코드를 변경한건 X)
[FE or BE chore] | 빌드 테스트 업데이트, 패키지 매니저를 설정하는 경우(프로덕션 코드를 변경한건 X)
[FE or BE rename] | 파일 혹은 폴더명을 수정하거나 옮기는 작업만 하는경우
[FE or BE remove] | 파일을 삭제하는 작업만 수행하는 경우에 사용


<!--EndFragment-->
</body>
</html>

</details>

<details>
<summary>5. 풀 리퀘스트 규칙</summary>

- title: [브랜치명] 제목
    - e.g.) [feat/fe-login] 로그인 구현
- 양식: 나중에 worklog와 readme 넣을 때 중요하니 잘 작성하세용
    
    ```
    ## 작업개요
    - 
    
    ## worklog
    - 
    
    ## trouble shooting & 어려웠던 점
    - 
    
    ```
    
- 관리방식:
    - 리뷰: 포지션별로
    - 각 풀리퀘스트는 누가 승인할 것인지: 포지션별로
    - merge 방식: squash

</details>

### 커뮤니케이션 규칙
- 어?! 금지
- 힘들면 당근 이모티콘 🥕 흔들기
- 밤새지 않기
- 휴가 하루 전까지 미리 이야기하기

### 모임 관련 규칙
- 공통 모임 시간:
    - 주 3회(월,수,금) 14시
    - 내용: 진행 상황 공유, 요구 사항 및 건의 사항 공유
- 포지션 별 모임 시간: 매일, 각 팀 별로 정하기
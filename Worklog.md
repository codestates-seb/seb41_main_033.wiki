## GAMETO Worklogs

### Front-End

<details>
<summary>김소라</summary>
 
내용 작성
</details>

<details>
<summary>신나현</summary>
 
내용 작성
</details>

<details>
<summary>손수빈</summary>
 
내용 작성
</details>

### Back-End
<details>
<summary>신대경</summary>
 
- **Role** : Team Member
- **Position** : Back-end
- **Stack** : Java, Spring, Spring Boot, Spring Data JPA, AWS S3, MySQL, H2 Database, Gradle, cloudType
- **Works** :
  1. 게임 DB 구축 및 랜덤 게임 GET 기능 구현
     * 게임 DB (korTitle, engTitle) 구축
     * 랜덤 게임 GET 기능 구현 (readRandomGameDB (랜덤 게임 추천) 숫자가 0이 나올 시, 0이 아닌 숫자가 나올 때까지 반복하는 기능 추가)
     * getGameDBs 의 keyword 조건 required = false 로 수정 (keyword가 없으면 단순 나열, keyword가 있으면 검색)
  2. 매칭 게시글 CRUD 기능 구현
     * matchBoard Rest API 엔드포인트 생성
     * matchBoard CRUD Business Logic 구현
     * pagination 구현 (default : 1페이지 당 8개 / query parameter 값 조정 가능)
     * matchBoard title, content read by keyword 구현 (검색어로 검색)
     * 각 필드값 validation 설정 (Custom Validator (@Tags.java) 이용)
     * 매치 게시글 작성자 및 회원 접근 권한 확인 로직 구현 (본인이 아니면 수정 / 삭제 불가)
     * blockedIdList 기반 매칭 게시글 filtering 로직 구현
     * 매치 게시글 / 인증 정보 매핑 작업 (인증 정보를 @AuthenticationPrincipal 로 가져와서 매치 게시글 entity와 매핑)
  3. 회원 프로필 이미지 CRUD 기능 구현
     * 회원가입 시, 기본 프로필 이미지 null 값 저장
     * 프로필 이미지 수정 기능 구현 (이미지 데이터 + 이미지 파일 저장)
     * 기존 Base64Encoding 방식에서, MultipartFile 방식으로 변경
     * 프로필 이미지 파일 저장소 : AWS S3 Bucket
  4. 그 외
     * AOP 활용 로그 기능 구현
     * verification 메소드 정리 (가독성 향상을 위한 verification 관련 메소드 명 변경 및 한 클래스로 통합)
     * cloudType 배포
</details>

<details>
<summary>양건모</summary>
 
내용 작성
</details>

<details>
<summary>조대희</summary>
 
내용 작성
</details>
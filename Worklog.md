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
 
- **Role** : Team Reader
- **Position** : Back-end
- **Stack** : Java, Spring, Spring Boot, Spring Data JPA, MySQL, H2 Database, Gradle, Redis, cloudType
- **Works** :
  1. 회원 CRUD 기능 구현
     * Member Rest API 엔드포인트 생성
     * Member CRUD Business Logic 구현
     * Dto, Entity 클래스에 유효성 검증 적용 (정규식 패턴 추가)
     * mapStruct를 사용하는 것이 아닌 직접 mapper 클래스를 입력하여 세부적인 사항 관리
     * 회원 프로필 조회 시 해당 회원이 쓴 스토리와 매칭게시글을 조회할 수 있도록 API 및 Business Logic 추가
     * 프로필 수정, 회원 삭제 시 접근 권한 확인 로직 구현 (회원 본인만 수정 및 회원 탈퇴가 가능)
  2. Security 구현
     * Security Configuration 설정
     * 비밀번호 암호화(Encoding) 설정
     * accessToken, refreshToken을 발급할 수 있도록 Tokenizer 구현 (JWT 구현)
     * 회원-비회원 구별 위한 권한 설정
     * Redis를 이용하여 로그아웃 시 토큰을 만료시간이 충족되기 전에 삭제할 수 있도록 변경
  3. 팔로우, 회원 좋아요, 차단 구현
     * Follow, MemberLike, Block API 추가
     * Follow, MemberLike, Block Business Logic 구현
     * Header로 받아오는 AccessToken을 @AuthenticationPrincipal을 이용하여 
       현재 화면을 보고 있는 회원의 정보를 추출, 그것을 이용하여 response에 화면을 보고 있는 회원이 
       팔로우, 좋아요, 차단을 했는 지의 Status 값을 주도록 설정
     * 회원 자신만 차단한 회원의 목록을 볼 수 있도록 API 및 Business Logic 구현
     * 회원 탈퇴 시 해당 회원의 팔로우, 좋아요, 차단 리스트를 삭제하도록 Business Logic 개선
     * 차단 시 팔로우와 회원 좋아요가 취소되도록 개선

</details>
### (해결중) 시큐리티 적용
- 원인
  - json파일을 파싱 못함
  - 폼로그인 시에는 로그인 확인

### (해결중) 회원가입 검증 `@validated`
- 원인
  - joinDTO에 `@data` 어노테이션을 붙여줬을때는 검증 불가
  - `@AllArgsConstructor` `@Getter` `@Setter` 붙여줬을때는 검증 가능
- 해결중
  - 아이디 중복 외에 검증은 리액트에서 처리 (이메일 입력양식, id, password, 이름의 공백 등)
  - 어노테이션을 통해 DB에 입력되지 않도록 2중 검증
  - > .w.s.m.s.DefaultHandlerExceptionResolver : Resolved [org.springframework.web.bind.MethodArgumentNotValidException: Validation failed for argument [0] in public org.springframework.http.ResponseEntity<java.lang.Object> com.jupiter.springboot.controller.MemberController.join(com.jupiter.springboot.dto.MemberJoinDto) with 3 errors: [Field error in object 'memberJoinDto' on field 'email': rejected value []; codes [NotBlank.memberJoinDto.email,NotBlank.email,NotBlank.java.lang.String,NotBlank]; arguments [org.springframework.context.support.DefaultMessageSourceResolvable: codes [memberJoinDto.email,email]; arguments []; default message [email]]; default message [공백일 수 없습니다]] [Field error in object 'memberJoinDto' on field 'username': rejected value []; codes [NotBlank.memberJoinDto.username,NotBlank.username,NotBlank.java.lang.String,NotBlank]; arguments [org.springframework.context.support.DefaultMessageSourceResolvable: codes [memberJoinDto.username,username]; arguments []; default message [username]]; default message [공백일 수 없습니다]] [Field error in object 'memberJoinDto' on field 'password': rejected value []; codes [NotBlank.memberJoinDto.password,NotBlank.password,NotBlank.java.lang.String,NotBlank]; arguments [org.springframework.context.support.DefaultMessageSourceResolvable: codes [memberJoinDto.password,password]; arguments []; default message [password]]; default message [공백일 수 없습니다]] ]



### (해결중) 회원가입 시 예외처리도...

### (해결) 리액트로 요청 데이터 넘겨줄 때 검색결과 데이터 넘겨주기
- 기존 
  - Front에서 날짜를 Back으로 넘겨주면 DB에서 해당 데이터 다 검색해서 넘겨줌
```java 
List<Driving> findByYearAndMonthAndDay(String year, String month, String day);
```
  - Front에서 필터링 해서 사용
```javascript
let suddenAcc = probs.data.filter((i) => i.suddenAcc === 1)
let suddenDrop = probs.data.filter((i) => i.suddenDrop === 1)
```
- 문제
  - 넘어가는  데이터의 갯수가 너무 많아서.. 응답이 느린거 같음...
  - 하루치 전체 데이터의 경우  15~20만건 정도 됨
  - Back에서 급가속, 급출발, 급감속, 급정지에 값이 있는 데이터만 넘겨주도록 하려고 했으나 날짜조건 AND (급가속OR급출발OR..) 처리를 못함
- 해결
  - `@Query` 어노테이션 사용해서 데이터 추출
```java
// 전체 데이터 추출
@Query("SELECT d FROM Driving d WHERE (d.year=?1 and d.month=?2 and d.day=?3) and (d.suddenAcc =?4 or d.suddenDeparture=?5 or d.suddenDrop=?6 or d.suddenStop=?7)")
List<Driving> findTotal(String year, String month, String day, int acc, int dep, int drop, int stop);

// 버스번호별 데이터 추출
@Query("SELECT d FROM Driving d WHERE (d.plate=?8 and d.year=?1 and d.month=?2 and d.day=?3) and (d.suddenAcc =?4 or d.suddenDeparture=?5 or d.suddenDrop=?6 or d.suddenStop=?7)")
List<Driving> findPlate(String year, String month, String day, int acc, int dep, int drop, int stop, String plate);
```
- 추가문제 발견
  - 추출데이터 개수 검증을 위하여 MySQL에서 실행해봤을때 
  - 급출발이면 무조건 급가속으로 데이터 저장되어있는것을 확인 => 전처리 데이터 다시 보기!
# Day 3 퀴즈: 로그인 흐름과 권한 (객관식 15문항 · 40분)

**1.** 로그인할 때 우리가 직접 구현해서 DB에서 회원을 조회하는 메서드는?
① `matches`  ② `encode`  ③ `loadUserByUsername`  ④ `getCurrentAuditor`

**2.** `loadUserByUsername`에서 해당 사용자가 없을 때 던지는 예외는?
① `UsernameNotFoundException`  ② `EntityNotFoundException`  ③ `DataIntegrityViolationException`  ④ `ResponseStatusException`

**3.** 로그인 시 입력한 비밀번호와 DB의 BCrypt 해시를 비교하는 주체는?
① `MemberController`
② `MemberRepository`
③ `loadUserByUsername` 안에 우리가 작성한 if문
④ 스프링 시큐리티가 `PasswordEncoder.matches`로 자동 비교

**4.** `loadUserByUsername`의 반환 타입은?
① `Member`  ② `UserDetails`  ③ `MemberDto`  ④ `Principal`

**5.** 로그인에 실패하면 어떻게 되는가? (`failureUrl("/member/login/error")`)
① `/member/login/error`로 이동하고, `loginError`가 `loginErrorMsg`를 모델에 담아 로그인 화면을 다시 보여 준다
② 500 에러가 난다
③ 회원가입 페이지로 이동한다
④ `/`로 이동한다

**6.** 교수님 코드에서 아이디가 `"admin"`인 사용자에게 부여되는 권한 문자열은?
① `ADMIN`  ② `admin`  ③ `ROLE_ADMIN`  ④ `ROLE_USER`

**7.** `hasRole('ADMIN')`과 같은 의미의 표현은?
① `hasRole('ROLE_ROLE_ADMIN')`  ② `isAuthenticated()`  ③ `hasAuthority('ADMIN')`  ④ `hasAuthority('ROLE_ADMIN')`

**8.** 컨트롤러 메서드의 `@PreAuthorize`가 동작하려면 필요한 설정은?
① `@EnableJpaAuditing`  ② `@EnableMethodSecurity(prePostEnabled = true)`  ③ `@EnableWebMvc`  ④ `csrf.disable()`

**9.** `/question/**`는 `permitAll()`이고, `GET /question/create` 메서드에는 `@PreAuthorize("isAuthenticated()")`가 있다. 비로그인 사용자가 `/question/create`에 접근하면?
① 로그인 페이지로 이동한다  ② 질문 등록 폼이 정상적으로 보인다  ③ 404 에러  ④ 질문 목록으로 이동한다

**10.** 컨트롤러 파라미터 `Principal principal`에서 `principal.getName()`이 돌려주는 값은?
① `Member` 엔티티  ② 비밀번호 해시  ③ 로그인한 사용자의 username  ④ 권한 목록

**11.** `<li sec:authorize="isAnonymous()">` 메뉴는 누구에게 보이는가?
① 로그인한 사용자에게만  ② 로그인하지 않은 사용자에게만  ③ 관리자에게만  ④ 항상

**12.** 화면에서 수정 버튼을 작성자에게만 보이게 했는데도, 컨트롤러에서 작성자를 **다시** 검사하는 이유는?
① 속도를 높이기 위해
② Thymeleaf가 `sec:` 속성을 무시하기 때문에
③ DB 트랜잭션 때문에
④ 주소창에 URL을 직접 입력하면 버튼 없이도 요청할 수 있기 때문에

**13.** 코드 어디에서든 현재 로그인한 사용자의 인증 정보를 꺼내는 방법은?
① `SecurityContextHolder.getContext().getAuthentication()`
② `request.getParameter("username")`
③ `memberRepository.findAll()`
④ `new Authentication()`

**14.** `@MappedSuperclass`에 대한 설명으로 옳은 것은?
① 자기 자신의 테이블을 만든다
② 엔티티 간 연관관계를 매핑한다
③ 테이블은 만들지 않고, 필드(컬럼)를 자식 엔티티에 물려준다
④ Repository를 자동으로 만든다

**15.** `BaseEntity`의 `@CreatedBy createdBy`에 들어가는 값은 어디서 오는가?
① 클라이언트가 보낸 hidden input
② `AuditorAware` 구현체가 SecurityContext에서 꺼낸 username
③ DB 트리거
④ `MemberDto`

---

## 답안표

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|   |   |   |   |   |   |   |   |   |    |    |    |    |    |    |

점수: __ / 15

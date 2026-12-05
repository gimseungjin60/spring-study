# Day 2 퀴즈: 시큐리티 설정과 회원가입 (객관식 15문항 · 40분)

**1.** 스프링 시큐리티의 필터 체인이 실행되는 시점은?
① 컨트롤러보다 먼저  ② 컨트롤러 실행 후  ③ 뷰 렌더링 후  ④ DB 저장 직전

**2.** `SecurityConfig`에서 `SecurityFilterChain`을 등록하는 방법은?
① `@Component` 클래스로 만든다  ② `@Bean` 메서드로 반환한다  ③ `application.yml`에만 적는다  ④ `@Controller`로 만든다

**3.** 다음 설정에서 로그인 **화면**을 보여 주는 URL은?
```java
http.formLogin(form -> form.loginPage("/member/login").defaultSuccessUrl("/").failureUrl("/member/login/error"));
```
① `/login`  ② `/member/login/error`  ③ `/`  ④ `/member/login`

**4.** 로그인 폼이 `POST /member/login`으로 전송될 때, 이 요청을 실제로 처리하는 것은?
① `MemberController`의 `@PostMapping("/member/login")` 메서드
② 스프링 시큐리티의 로그인 처리 필터
③ `MemberRepository`
④ Thymeleaf

**5.** `usernameParameter("username")` 설정과 반드시 일치해야 하는 것은?
① 엔티티의 테이블명  ② DB 컬럼명  ③ 컨트롤러 메서드 이름  ④ 로그인 폼 `<input>`의 `name` 속성

**6.** 아래 설정에서 로그인하지 **않은** 사용자가 `POST /answer/create/1`을 요청하면? (폼에 CSRF 토큰은 정상적으로 들어 있다고 가정)
```java
.requestMatchers("/question/**").permitAll()
.requestMatchers("/member/**").permitAll()
.anyRequest().authenticated()
```
① 정상적으로 답변이 등록된다  ② 404 에러  ③ 로그인 페이지로 이동한다  ④ 500 에러

**7.** `authorizeHttpRequests` 규칙에 대한 설명으로 옳지 **않은** 것은?
① 위에서부터 차례로 검사한다
② `permitAll()`은 누구나 접근할 수 있게 한다
③ `anyRequest()`는 맨 앞에 두어야 한다
④ `authenticated()`는 로그인한 사용자만 접근할 수 있게 한다

**8.** `/css/**`, `/js/**`를 `permitAll()`에 넣는 이유는?
① 로그인하지 않은 사용자에게도 정적 리소스(CSS/JS)를 보여 주기 위해
② CSS 파일을 암호화하기 위해
③ CSRF를 끄기 위해
④ JS 파일을 DB에 저장하기 위해

**9.** CSRF 보호가 켜진 상태에서 CSRF 토큰 **없이** POST 폼을 보내면?
① 200 OK  ② 302 리다이렉트  ③ 404 Not Found  ④ 403 Forbidden

**10.** `BCryptPasswordEncoder`에 대한 설명으로 옳은 것은?
① 같은 비밀번호를 두 번 `encode`하면 항상 같은 결과가 나온다
② 저장된 해시는 `decode`로 원래 비밀번호를 복원할 수 있다
③ 비밀번호 비교는 `matches(평문, 해시)`로 한다
④ 비밀번호를 평문으로 저장한다

**11.** 회원가입 시 `MemberService.createMember`에서 비밀번호에 하는 처리는?
① `passwordEncoder.encode(password1)`  ② `passwordEncoder.matches(password1)`  ③ `password1.equals(password2)`  ④ 아무 처리도 하지 않는다

**12.** `MemberDto`의 `Boolean registration` 필드(체크박스, 반드시 체크해야 함)에 붙은 어노테이션은?
① `@NotEmpty`  ② `@Email`  ③ `@Size`  ④ `@AssertTrue`

**13.** 다음 중 `@Valid`와 `BindingResult`의 사용법으로 옳은 것은?
① `signup(BindingResult br, Model model, @Valid MemberDto dto)`
② `signup(@Valid MemberDto dto, BindingResult br, Model model)`
③ `signup(@Valid MemberDto dto, Model model)` 안에서 `new BindingResult()` 생성
④ `BindingResult`는 서비스 계층에서 받는다

**14.** 비밀번호 확인이 다를 때 `bindingResult.rejectValue("password2", "passwordIncorrect", "2개의 패스워드가 일치하지 않습니다.")`를 호출한다. 이 메서드의 역할은?
① 전역(global) 에러를 등록한다
② `password2` 필드에 에러를 등록한다
③ DB에서 password2를 삭제한다
④ 예외를 던져 500 에러를 낸다

**15.** 교수님 코드의 `Member` 엔티티에서 **unique 제약**이 걸린 필드는?
```java
@Column(nullable = false) private String username;
private String password;
@Column(unique = true, nullable = false) private String email;
```
① username  ② password  ③ email  ④ 없음

---

## 답안표

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|   |   |   |   |   |   |   |   |   |    |    |    |    |    |    |

점수: __ / 15

# Day 2 — 스프링 시큐리티 ①: SecurityConfig와 회원가입

교재: `config/SecurityConfig.java`, `member/controller/MemberController.java`, `member/dto/MemberDto.java`, `member/service/MemberService.java`, `templates/member/*.html`

---

## 1. 시큐리티를 추가하면 무엇이 달라지나

`build.gradle`에 `spring-boot-starter-security`를 추가하는 순간, **모든 요청 앞에 "검문소(필터 체인)"가 생깁니다.**
설정이 없으면 모든 페이지가 잠기고 기본 로그인 화면이 뜹니다.
그래서 우리가 **"어디는 열고, 어디는 잠그고, 로그인은 어떻게 할지"**를 `SecurityConfig`에 적습니다.

```
브라우저 요청 → [Security 필터 체인: 로그인 확인 · 권한 확인 · CSRF 확인] → DispatcherServlet → Controller
```
필터는 **컨트롤러보다 먼저** 실행됩니다. 그래서 막힌 요청은 컨트롤러까지 가지도 않습니다.

---

## 2. SecurityConfig 한 줄씩 읽기

```java
@Configuration                                   // 이 클래스는 설정 클래스 (@Bean을 등록함)
@EnableWebSecurity                               // 웹 보안 활성화
@EnableMethodSecurity(prePostEnabled = true)     // @PreAuthorize 사용 허용 (Day 3)
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {

        http.formLogin(form -> form                  // ① 폼 로그인 방식 사용
                .loginPage("/member/login")          //   우리가 만든 로그인 화면 URL
                .defaultSuccessUrl("/")              //   로그인 성공 후 이동
                .failureUrl("/member/login/error")   //   실패 시 이동
                .usernameParameter("username")       //   form의 아이디 input name
                .passwordParameter("password")       //   form의 비밀번호 input name
                .permitAll()                         //   로그인 관련 URL은 누구나 접근
        );

        http.logout(Customizer.withDefaults());      // ② 기본 로그아웃 설정
        //http.csrf(csrf -> csrf.disable());         // ③ CSRF 끄기 (주석 = 켜져 있음)

        http.authorizeHttpRequests((authorize) -> authorize   // ④ URL별 접근 권한
                .requestMatchers("/css/**", "/js/**").permitAll()
                .requestMatchers("/").permitAll()
                .requestMatchers("/question/**").permitAll()
                .requestMatchers("/member/**").permitAll()
                .anyRequest().authenticated());       //   나머지는 로그인해야 접근 가능

        return http.build();
    }

    @Bean
    public PasswordEncoder passwordEncoder() { return new BCryptPasswordEncoder(); }   // ⑤

    @Bean
    public AuthenticationManager authenticationManager(
            AuthenticationConfiguration authenticationConfiguration) throws Exception {
        return authenticationConfiguration.getAuthenticationManager();               // ⑥
    }
}
```

### ① formLogin: 꼭 알아야 할 3가지
- **POST `/member/login`을 처리하는 컨트롤러는 없습니다.** `loginPage`만 지정하면 로그인 처리 URL도 같은 주소(POST)가 되고, **시큐리티 필터가 가로채서 처리**합니다. `MemberController`에는 GET `/member/login`(화면 보여주기)만 있습니다.
- `usernameParameter("username")`는 `login.html`의 `<input name="username">`과 **이름이 같아야** 합니다.
- `defaultSuccessUrl("/")`: 로그인 전에 원래 가려던 페이지가 있으면(예: `/question/create`에서 튕긴 경우) **그 페이지로 돌아갑니다.** 없을 때만 `/`로 갑니다. (`defaultSuccessUrl("/", true)`라고 쓰면 항상 `/`로 갑니다.)

### ④ authorizeHttpRequests
- 위에서부터 차례로 검사하고, **처음 일치한 규칙**을 적용합니다. `anyRequest()`는 반드시 마지막에 둡니다.
- `permitAll()`은 누구나, `authenticated()`는 로그인한 사용자만 접근할 수 있습니다.
- 목록에 없는 `/answer/**`는 `anyRequest().authenticated()`에 걸립니다. 그래서 로그인하지 않고 답변을 등록하면 **로그인 페이지로 이동**합니다.
- `/css/**`, `/js/**`를 열어 두지 않으면 로그인 페이지의 부트스트랩 CSS도 막힙니다.
- 람다 DSL `http.formLogin(form -> form...)`은 최신 버전 방식입니다. 예전의 `.and()`로 이어 쓰는 방식은 더 이상 쓰지 않습니다.

### ③ CSRF (Cross-Site Request Forgery, 사이트 간 요청 위조)
- 다른 사이트가 내 로그인 상태를 이용해 몰래 POST를 보내는 공격입니다. 시큐리티는 **기본으로 CSRF 보호가 켜져 있습니다.**
- 그래서 **POST 폼에는 CSRF 토큰**이 필요합니다. 토큰이 없으면 **403 Forbidden**이 납니다.
  ```html
  <input type="hidden" th:name="${_csrf.parameterName}" th:value="${_csrf.token}">
  ```
- `login.html`과 `signup.html`에 직접 넣어 두었습니다. 참고로 `th:action`을 쓰는 폼은 Thymeleaf가 토큰을 **자동으로** 넣어 줍니다.
- GET 요청에는 CSRF 검사가 없습니다.

### ⑤ PasswordEncoder: BCrypt
- 비밀번호를 **그대로 저장하지 않고 해시(단방향 암호화)**해서 저장합니다. 복호화는 불가능합니다.
- 같은 비밀번호를 두 번 `encode`해도 **매번 결과가 다릅니다** (salt가 랜덤이기 때문). 그래서 `equals`로 비교하면 안 되고 **`matches(평문, 해시)`**로 비교합니다.
- `@Bean`으로 등록했기 때문에 `MemberService`에서 `private final PasswordEncoder passwordEncoder;`로 주입받아 씁니다.

---

## 3. 회원가입: 데이터가 어떻게 이동하나

```
[GET /member/signup]  MemberController.signup(MemberDto memberDto)
    → 빈 MemberDto가 모델에 자동으로 담김 → signup.html (th:object="${memberDto}")

[POST /member/signup]  (CSRF 토큰 포함)
 ① 폼 값 → MemberDto에 자동 바인딩 (username, password1, password2, email, gender, department, registration)
 ② @Valid → MemberDto의 검증 어노테이션 검사 → 결과는 BindingResult에
 ③ bindingResult.hasErrors()  → true면 signup.html 다시 (th:errors로 메시지 표시)
 ④ password1 ≠ password2      → bindingResult.rejectValue("password2", "passwordIncorrect", "...")
 ⑤ memberService.createMember(memberDto)
      → Member.builder()...password(passwordEncoder.encode(password1))...build()
      → memberRepository.save(member)  → INSERT
 ⑥ 중복이면 DataIntegrityViolationException → errorMsg를 모델에 담아 alert로 표시
 ⑦ 성공 → redirect:/
```

### MemberDto 검증 어노테이션 (객관식 단골)

| 어노테이션 | 필드 | 의미 |
|---|---|---|
| `@NotEmpty` | username, password1, password2, email | null이 아니고 빈 문자열("")도 아님 (문자열·컬렉션) |
| `@Size(min=3, max=30)` | username | 길이 제한 |
| `@Email` | email | 이메일 형식 |
| `@NotNull` | gender, department (enum) | null만 아니면 됨 |
| `@AssertTrue` | registration (Boolean) | 반드시 true여야 함 (체크박스 동의) |

- `@Valid` 바로 **다음 파라미터**가 `BindingResult`여야 합니다. 그렇지 않으면 검증에 실패할 때 400 에러가 납니다.
- `rejectValue("필드명", 에러코드, 기본메시지)`는 **특정 필드** 에러, `reject(에러코드, 메시지)`는 **전역** 에러입니다.

### 중복 가입은 어떻게 막히나
- 교수님 코드의 `Member`에서 `email`은 `@Column(unique = true)`, `username`은 unique가 **없습니다.** (내 Spring_A는 username에도 unique를 추가함)
- DB의 unique 제약을 위반하면 → `DataIntegrityViolationException`이 발생하고 → 컨트롤러의 catch에서 처리합니다.

### Enum 저장
- `@Enumerated(EnumType.STRING)`은 `"CSE"`처럼 **이름 문자열**로 저장합니다. 기본값인 `ORDINAL`은 0, 1, 2 같은 순서 번호로 저장하므로, 중간에 enum을 추가하면 데이터가 꼬입니다.

---

## 4. 시험 직전 요약
- 시큐리티 = **컨트롤러 앞의 필터 체인**
- `@Configuration` + `@EnableWebSecurity` + `@Bean SecurityFilterChain`
- `formLogin`: `loginPage`, `defaultSuccessUrl`, `failureUrl`, `usernameParameter`, `passwordParameter`. **POST 로그인 처리는 시큐리티가 담당** (컨트롤러 없음)
- `authorizeHttpRequests`: `requestMatchers(...).permitAll()` → 마지막에 `anyRequest().authenticated()`
- CSRF는 기본 ON → POST 폼에 `_csrf` 토큰 필요, 없으면 **403**
- BCrypt: `encode`(저장할 때), `matches`(비교할 때). 같은 평문이라도 해시는 매번 다름
- `@Valid` + `BindingResult`, `rejectValue`, `@NotEmpty` / `@NotNull` / `@AssertTrue` / `@Email` / `@Size`
- 중복 → `DataIntegrityViolationException`
- `@Enumerated(EnumType.STRING)`

📖 공식 문서: https://docs.spring.io/spring-security/reference/servlet/authorization/authorize-http-requests.html

# Day 2 — 스프링 시큐리티 ①: SecurityConfig와 회원가입

> **오늘 목표**: "로그인 안 한 사람은 어디까지 들어올 수 있고, 회원가입 버튼을 누르면 비밀번호가 어떤 모양으로 DB에 들어가는가?"를 말로 설명할 수 있게 되는 것
> **읽는 시간**: 천천히 35~40분. 각 섹션 끝의 ✋ 확인 질문은 꼭 머릿속으로 답해 보고 정답을 열어 보세요.
> **교재 파일**: `config/SecurityConfig.java`, `member/controller/MemberController.java`, `member/dto/MemberDto.java`, `member/service/MemberService.java`, `member/entity/Member.java`, `templates/member/login.html`, `templates/member/signup.html`

---

## 1. 시큐리티를 넣으면 무엇이 달라지나요?

### 시큐리티가 없을 때
지금까지 만든 SBB는 주소만 알면 누구나 모든 페이지에 들어올 수 있었어요. `/question/create`를 쳐도 바로 질문 등록 화면이 나오고, 누가 썼는지도 알 수 없었죠.
회원가입·로그인·"작성자만 수정" 같은 기능을 만들려면, **요청이 들어올 때마다 "너 누구야? 들어와도 돼?"를 검사하는 장치**가 필요해요. 그게 스프링 시큐리티예요.

### 새 용어: 필터, 필터 체인
- **필터(Filter)**: 요청이 컨트롤러에 도착하기 **전에** 먼저 요청을 받아서 검사하거나 손질하는 객체예요.
- **필터 체인(Filter Chain)**: 그런 필터 여러 개가 줄지어 연결된 것이에요. 요청은 첫 번째 필터부터 차례로 통과해야 해요.

> 🏢 **비유**: 회사 건물 1층의 **보안 검색대 여러 개**를 떠올려 보세요. 출입증 확인 → 가방 검사 → 방문 목적 확인을 차례로 통과해야 사무실(컨트롤러)에 들어갈 수 있어요. 검색대에서 막히면 사무실 사람은 그 방문객이 왔었는지조차 몰라요.

`build.gradle`에 `spring-boot-starter-security` 한 줄을 추가하는 순간, 이 검색대가 **모든 요청 앞에** 자동으로 설치돼요.

요청이 흘러가는 순서를 문장으로 따라가 볼게요.
1. 브라우저가 `/question/list` 같은 요청을 보내요.
2. 요청은 먼저 **시큐리티 필터 체인**을 통과해요. 여기서 로그인 여부, 접근 권한, CSRF 토큰(5장) 같은 것을 검사해요.
3. 통과하면 **DispatcherServlet**(스프링 MVC의 '안내 데스크'. 요청 주소를 보고 어느 컨트롤러 메서드로 보낼지 정해 주는 객체)으로 가요.
4. 마지막으로 우리가 만든 **컨트롤러 메서드**가 실행돼요.

그래서 중요한 결론이 나와요. **필터는 컨트롤러보다 먼저 실행되고, 필터에서 막힌 요청은 컨트롤러까지 가지 못해요.**

![그림 1. 시큐리티 필터 체인 = 컨트롤러 앞의 검문소](img/01-filter-chain.svg)

그림에서 주황색 상자(필터 체인)가 컨트롤러보다 **왼쪽, 즉 앞**에 있는 걸 보세요. 아래쪽 빨간 상자는 각 검문소에서 막혔을 때의 결과예요. 막히면 오른쪽 Controller까지 화살표가 이어지지 않아요.

### 왜 이렇게 하나요?
보안 검사를 컨트롤러마다 `if (로그인 안 했으면) ...`으로 직접 쓰면, 하나만 빠뜨려도 구멍이 생겨요. 필터에 모아 두면 **한 곳에서 일괄 검사**하니까 빠뜨릴 일이 없어요.

### 설정이 하나도 없으면?
시큐리티를 추가하고 아무 설정도 하지 않으면, 스프링이 기본으로 **모든 페이지를 잠그고** 자체 기본 로그인 화면을 보여 줘요. 그래서 "어디는 열고, 어디는 잠그고, 로그인은 우리 화면으로 하겠다"를 직접 적어 줘야 해요. 그 설정 파일이 `SecurityConfig`예요.

#### ✋ 확인 질문
로그인 안 한 사용자의 요청이 시큐리티에서 막혔어요. 이때 컨트롤러 메서드는 실행될까요?
<details><summary>정답 보기</summary>
실행되지 않아요. 필터 체인은 컨트롤러보다 <b>먼저</b> 실행되고, 거기서 막힌 요청은 컨트롤러에 도착하지 못해요.
</details>

---

## 2. SecurityConfig의 뼈대: `@Configuration`, `@Bean`, `@EnableWebSecurity`

### 새 용어: 빈(Bean)
- **빈**은 스프링이 직접 만들어서 보관하고 있다가, 필요한 곳에 넣어 주는 객체예요.
- 지금까지 `@Service`, `@Controller`를 붙인 클래스도 모두 빈이었어요. 그래서 `private final QuestionService questionService;`라고만 써도 스프링이 넣어 줬던 거예요.

> 🧰 **비유**: 회사의 **공용 공구함**이에요. 공구(객체)를 각자 사 오지(`new`) 않고, 공구함 관리자(스프링)가 하나 준비해 두면 필요한 사람이 가져다 써요.

빈을 등록하는 방법은 두 가지예요.
1. 클래스에 `@Component`(또는 `@Service`, `@Controller`, `@Repository`)를 붙이는 방법
2. `@Configuration` 클래스 안에서 <strong>메서드에 `@Bean`</strong>을 붙이고, 그 메서드가 객체를 `return`하게 하는 방법

시큐리티 설정은 **2번 방법**을 써요. `SecurityFilterChain`이나 `BCryptPasswordEncoder`는 스프링·시큐리티가 만든 클래스라서, 우리가 그 클래스 파일에 `@Component`를 붙일 수 없기 때문이에요.

### 코드 전체 보기
이 코드가 하는 일: **"어떤 URL을 누구에게 열지, 로그인은 어떻게 할지"를 정한 필터 체인 하나와, 비밀번호 암호화 도구를 빈으로 등록해요.**
설명은 코드 안 주석(`//`)에 한 줄씩 달아 뒀어요. 위에서부터 순서대로 읽으면 돼요.

```java
// ① 설정 클래스라는 표시예요.
//    이 어노테이션이 빈을 직접 만드는 건 아니에요.
//    "이 클래스 안에 @Bean 메서드가 있으니 찾아서 실행해 줘"라고 스프링에게 알려 주는 역할이에요.
//    그러면 스프링이 각 @Bean 메서드가 return한 객체를 빈으로 등록해요.
@Configuration

// ② 웹 보안(스프링 시큐리티) 기능을 켜요.
//    자바(JDK) 기본 기능이 아니라 "스프링 시큐리티" 라이브러리가 제공하는 어노테이션이에요.
//    (build.gradle에 spring-boot-starter-security를 추가해야 쓸 수 있어요)
@EnableWebSecurity

// ③ 메서드 단위 보안을 켜요. 컨트롤러 메서드 위에 @PreAuthorize("isAuthenticated()")를 쓸 수 있게 돼요.
//    이게 없으면 @PreAuthorize는 에러 없이 "조용히 무시"돼요. (Day 3에서 자세히)
@EnableMethodSecurity(prePostEnabled = true)
public class SecurityConfig {

    // ④ 보안 규칙 묶음(필터 체인)을 빈으로 등록하는 메서드예요.
    //    스프링이 HttpSecurity라는 "설정 도우미"를 넣어 주면,
    //    우리는 거기에 규칙을 적고 마지막에 http.build()로 완성품을 돌려줘요.
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {

        // ⑤ 폼 로그인 설정 (4장에서 자세히)
        //    form -> form.xxx() 모양 = "람다 DSL":
        //    "formLogin 설정 객체를 form이라는 이름으로 받아서, 그 위에 옵션을 줄줄이 붙인다"라고 읽어요.
        http.formLogin(form -> form
                .loginPage("/member/login")          // 로그인 "화면" 주소 (내가 만든 login.html을 보여 줌)
                .defaultSuccessUrl("/")              // 로그인 성공하면 이동할 곳 (원래 가려던 곳이 있으면 그곳)
                .failureUrl("/member/login/error")   // 로그인 실패하면 이동할 곳
                .usernameParameter("username")       // 폼 <input name="username">의 값을 아이디로 사용
                .passwordParameter("password")       // 폼 <input name="password">의 값을 비밀번호로 사용
                .permitAll()                         // 로그인 화면 자체는 누구나 볼 수 있게
        );
        // ※ loginProcessingUrl(...)을 안 적었으니 로그인 "처리(POST)" 주소도 /member/login이에요.
        //   POST /member/login은 컨트롤러가 아니라 시큐리티 필터가 받아서 처리해요.

        // ⑥ 로그아웃을 기본 설정으로 켜요. withDefaults() = "따로 바꿀 것 없이 기본값으로".
        //    기본 로그아웃 주소는 POST /logout이에요. (Day 3에서 자세히)
        http.logout(Customizer.withDefaults());

        // ⑦ 이 줄이 주석 처리되어 있으니 CSRF 보호는 "켜져 있는" 상태예요. (5장에서 자세히)
        //    켜져 있으면 POST 폼에 _csrf 토큰이 없을 때 403이 나요.
        //http.csrf(csrf -> csrf.disable());

        // ⑧ URL별 출입 규칙 (3장에서 자세히)
        //    위에서부터 차례로 검사하고, "처음 맞는 규칙 하나만" 적용해요.
        http.authorizeHttpRequests((authorize) -> authorize
                .requestMatchers("/css/**", "/js/**").permitAll()  // CSS·JS 파일: 누구나 (로그인 화면도 꾸며야 하니까)
                .requestMatchers("/").permitAll()                  // 메인 화면: 누구나
                .requestMatchers("/question/**").permitAll()       // 질문 목록·상세 등: 누구나
                .requestMatchers("/member/**").permitAll()         // 로그인·회원가입 화면: 누구나 (가입은 로그인 전에 하니까)
                .anyRequest().authenticated());                    // 위에 안 걸린 나머지 전부: 로그인한 사람만 → 반드시 맨 마지막

        return http.build();  // 적은 규칙으로 필터 체인을 완성해서 돌려줌 → 스프링이 빈으로 등록
    }

    // ⑨ 비밀번호 암호화 도구를 빈으로 등록해요. (6장에서 자세히)
    //    회원가입 때 encode(평문)로 암호화해서 저장하고, 로그인 때 matches(평문, 암호문)로 비교해요.
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    // ⑩ 로그인 검사를 총괄하는 AuthenticationManager를 빈으로 꺼내 둬요.
    //    (이 빈이 없어도 폼 로그인은 동작해요. Day 3의 로그인 흐름에서 등장해요)
    @Bean
    public AuthenticationManager authenticationManager(
            AuthenticationConfiguration authenticationConfiguration) throws Exception {
        return authenticationConfiguration.getAuthenticationManager();
    }
}
```

#### ✋ 확인 질문
`SecurityFilterChain`을 스프링에 등록할 때, 클래스에 `@Component`를 붙이지 않고 `@Bean` 메서드를 쓰는 이유는 뭘까요?
<details><summary>정답 보기</summary>
<code>SecurityFilterChain</code>은 우리가 만든 클래스가 아니라서 그 클래스 파일에 어노테이션을 붙일 수 없어요. 그래서 <code>@Configuration</code> 클래스 안에서 <code>@Bean</code> 메서드로 객체를 만들어 <code>return</code>하는 방식으로 등록해요.
</details>

---

## 3. URL별 출입 규칙: `authorizeHttpRequests`

이 코드가 하는 일: **요청 주소를 보고 "누구나 OK"인지 "로그인한 사람만 OK"인지 정해요.**

```java
http.authorizeHttpRequests((authorize) -> authorize
        .requestMatchers("/css/**", "/js/**").permitAll()
        .requestMatchers("/").permitAll()
        .requestMatchers("/question/**").permitAll()
        .requestMatchers("/member/**").permitAll()
        .anyRequest().authenticated());
```

1. `requestMatchers("/css/**", "/js/**")`: `/css/`나 `/js/`로 시작하는 모든 주소예요. `**`는 "그 아래 하위 경로 전부"라는 뜻이에요. 예를 들어 `/css/bootstrap.min.css`가 해당돼요.
2. `.permitAll()`: **누구나**(로그인 안 해도) 접근할 수 있어요.
3. `requestMatchers("/")`: 메인 화면이에요.
4. `requestMatchers("/question/**")`: 질문 목록(`/question/list`), 상세(`/question/5`) 등 질문 관련 주소 전부예요.
5. `requestMatchers("/member/**")`: 로그인 화면, 회원가입 화면 등이에요. 회원가입은 당연히 로그인 **전에** 해야 하니까 열어 둬야 해요.
6. `.anyRequest().authenticated()`: **위에서 걸리지 않은 나머지 모든 주소**는 로그인한 사람만 들어올 수 있어요.

### 규칙은 위에서부터, 처음 맞는 것 하나만
시큐리티는 이 목록을 **위에서부터 차례로** 보다가, 요청 주소와 **처음으로 맞는 규칙 하나**를 적용하고 검사를 끝내요.
그래서 `anyRequest()`는 반드시 **맨 마지막**에 둬야 해요. `anyRequest()`는 모든 주소에 맞기 때문에, 맨 앞에 두면 그 뒤의 규칙들이 한 번도 쓰이지 않아요. (실제로 스프링은 `anyRequest()` 뒤에 다른 규칙을 쓰면 실행할 때 에러를 내요.)

![그림 2. URL 규칙은 위에서부터, 처음 맞는 하나만 적용](img/02-url-rules.svg)

그림에서 왼쪽 요청이 오른쪽 규칙 ①부터 차례로 내려가며 비교되는 걸 보세요. `/question/list`는 ③에서 멈추고, 어디에도 안 맞는 `/answer/create/1`은 맨 아래 ⑤ `anyRequest()`까지 내려가서 로그인 페이지로 보내져요.

### 목록에 없는 주소는? `/answer/**` 예시
`/answer/create/1`(답변 등록)은 위 목록 어디에도 없어요. 그러면 마지막 `anyRequest().authenticated()`에 걸려요.
로그인 안 한 사람이 답변 등록을 누르면 어떻게 될까요? 시큐리티가 "로그인이 필요하네" 하고 **로그인 페이지(`/member/login`)로 보내요(리다이렉트).** 에러 화면이 뜨는 게 아니에요.

### 왜 `/css/**`, `/js/**`를 열어 두나요?
로그인 화면도 부트스트랩 CSS로 꾸며져 있어요. CSS 파일도 결국 브라우저가 서버에 **요청해서 받아 가는 파일**이라서, 이걸 열어 두지 않으면 로그인 안 한 사람은 CSS를 못 받아요. 그러면 로그인 화면 디자인이 다 깨져서 보여요.

#### ✋ 확인 질문
규칙 목록 맨 위에 `.anyRequest().authenticated()`를 두면 왜 안 될까요?
<details><summary>정답 보기</summary>
규칙은 위에서부터 검사하고 처음 맞는 하나만 적용돼요. <code>anyRequest()</code>는 모든 요청에 맞기 때문에 맨 위에 두면 그 아래 <code>permitAll()</code> 규칙이 적용될 기회가 없어요. 그래서 반드시 맨 마지막에 둬요.
</details>

---

## 4. 폼 로그인 설정: `formLogin`

이 코드가 하는 일: **"로그인은 우리가 만든 화면(`/member/login`)에서, 이 이름의 입력칸으로 받고, 성공/실패 시 여기로 보내라"를 정해요.**

```java
http.formLogin(form -> form
        .loginPage("/member/login")
        .defaultSuccessUrl("/")
        .failureUrl("/member/login/error")
        .usernameParameter("username")
        .passwordParameter("password")
        .permitAll()
);
```

1. `.loginPage("/member/login")`: 로그인 **화면**의 주소예요. 로그인이 필요한 곳에 들어가려던 사람은 이 주소로 보내져요.
2. `.defaultSuccessUrl("/")`: 로그인에 성공하면 갈 곳이에요. (아래에서 자세히 볼 함정이 있어요.)
3. `.failureUrl("/member/login/error")`: 아이디나 비밀번호가 틀리면 이 주소로 보내요.
4. `.usernameParameter("username")`: 로그인 폼에서 <strong>아이디가 담긴 입력칸의 `name`</strong>이 `username`이라는 뜻이에요.
5. `.passwordParameter("password")`: 비밀번호 입력칸의 `name`이 `password`라는 뜻이에요.
6. `.permitAll()`: 로그인 관련 주소는 누구나 접근할 수 있게 해요. (로그인 화면을 잠가 버리면 아무도 로그인을 못 하겠죠.)

### 함정 ①: POST 로그인을 처리하는 컨트롤러는 없어요
`MemberController`를 열어 보면 로그인 관련 메서드는 이것뿐이에요.

```java
@GetMapping("/login")
public String login() {
    return "member/login";
}

@GetMapping("/login/error")
public String loginError(Model model) {
    model.addAttribute("loginErrorMsg", "아이디 또는 비밀번호를 확인해주세요.");
    return "member/login";
}
```

1. `GET /member/login`: 로그인 **화면을 보여 주기만** 해요.
2. `GET /member/login/error`: 실패했을 때 에러 메시지를 모델에 담아 같은 화면을 다시 보여 줘요.

**`@PostMapping("/login")`은 어디에도 없어요.** 그럼 로그인 버튼을 눌러 보내는 `POST /member/login`은 누가 처리할까요?
`loginPage("/member/login")`만 지정하면, 시큐리티는 <strong>"로그인 처리 주소도 같은 주소(POST)로 쓰겠다"</strong>고 정해요. 그리고 그 POST 요청을 **시큐리티 필터가 중간에 가로채서** 직접 아이디·비밀번호를 검사해요.
(1장에서 필터는 컨트롤러보다 먼저 실행된다고 했죠? 그래서 컨트롤러가 없어도 되는 거예요.)
처리 주소를 화면 주소와 **다르게** 하고 싶을 때만 `.loginProcessingUrl("/member/loginProc")`처럼 따로 적어요. 교수님 코드에는 이 줄이 **없으니** 처리 주소도 `/member/login`이에요.

### 함정 ②: 입력칸의 name이 설정과 같아야 해요
이 코드가 하는 일: 로그인 화면에서 아이디·비밀번호를 받아 `POST /member/login`으로 보내요.

```html
<form th:action="@{/member/login}"  method="post">
    <div class="mb-3">
        <label for="username" class="form-label">사용자ID</label>
        <input type="text" name="username" id="username" class="form-control">
    </div>
    <div class="mb-3">
        <label for="password" class="form-label">비밀번호</label>
        <input type="password" name="password" id="password" class="form-control">
    </div>
    <div class="mb-3">
        <p th:if="${loginErrorMsg}" class="error" th:text="${loginErrorMsg}"></p>
        <button class="btn btn-primary">로그인</button>
        <button type="button" class="btn btn-primary" onClick="location.href='/member/signup'">회원가입</button>
        <input type="hidden" th:name="${_csrf.parameterName}" th:value="${_csrf.token}">
    </div>
</form>
```

1. `th:action="@{/member/login}" method="post"`: 폼을 `POST /member/login`으로 보내요. 이 요청을 시큐리티 필터가 받아요.
2. `name="username"`: 브라우저는 폼을 보낼 때 `username=입력값`처럼 **name을 이름표로** 붙여 보내요. 시큐리티는 `usernameParameter("username")`에 적힌 이름표로 값을 꺼내요. 그래서 **둘이 같아야 해요.** name을 `userId`로 바꾸면 시큐리티는 아이디를 찾지 못해 로그인에 실패해요.
3. `name="password"`: 비밀번호도 마찬가지예요.
4. `th:if="${loginErrorMsg}"`: 실패해서 `/member/login/error`로 왔을 때만 에러 메시지를 보여 줘요.
5. hidden `_csrf`: 5장에서 설명해요.

### 함정 ③: `defaultSuccessUrl("/")`이 항상 `/`로 가지는 않아요
상황을 하나 들어 볼게요. 로그인 안 한 사람이 질문 등록(`GET /question/create`)을 누르면 로그인 페이지로 튕겨요. (어? `/question/**`는 `permitAll()`인데요? 맞아요. URL 규칙에서는 통과하지만, 교수님 코드는 이 컨트롤러 메서드에 `@PreAuthorize("isAuthenticated()")`를 따로 붙여 두어서 결국 로그인 페이지로 보내져요. Day 3에서 자세히 봐요.) 이때 시큐리티는 **"이 사람이 원래 가려던 곳은 /question/create였지"를 기억해 둬요.**
로그인에 성공하면 `/`가 아니라 **원래 가려던 `/question/create`로 돌려보내 줘요.** 원래 가려던 곳이 없을 때(처음부터 로그인 버튼을 누른 경우)만 `/`로 가요. (시큐리티가 이렇게 기억해 두는 건 GET 요청뿐이에요.)
만약 "무조건 `/`로 보내고 싶다"면 `defaultSuccessUrl("/", true)`처럼 두 번째 값에 `true`를 넣어요.

### 새 용어: 세션
로그인에 성공하면 "이 사람은 로그인했음"이라는 정보를 서버가 **세션**에 보관해요.
- **세션(Session)**: 서버가 브라우저 한 명 한 명을 구분해서 정보를 잠깐 기억해 두는 보관함이에요.

> 🎢 **비유**: 놀이공원 입구에서 표를 확인하고 **손목 밴드**를 채워 주는 것과 같아요. 그다음부터는 놀이기구마다 표를 다시 보여 줄 필요 없이 밴드만 보여 주면 돼요.

그래서 한 번 로그인하면 다음 요청부터는 다시 로그인하지 않아도 돼요. 세션 안에 무엇이 들어가는지는 Day 3에서 자세히 봐요.

#### ✋ 확인 질문
로그인 폼이 `POST /member/login`으로 전송될 때, 이 요청을 실제로 처리하는 것은 `MemberController`일까요, 시큐리티일까요?
<details><summary>정답 보기</summary>
시큐리티예요. <code>MemberController</code>에는 GET 메서드(화면 보여 주기)만 있어요. <code>loginPage</code>를 지정하면 같은 주소의 POST가 로그인 처리 주소가 되고, 시큐리티 필터가 이 요청을 가로채 처리해요.
</details>

---

## 5. CSRF: 왜 폼마다 이상한 hidden 값이 들어 있나요?

### 새 용어: CSRF (Cross-Site Request Forgery, 사이트 간 요청 위조)
**다른 (나쁜) 사이트가, 내가 로그인해 둔 상태를 이용해서 내 이름으로 몰래 요청을 보내는 공격**이에요.

예를 들어 볼게요. 내가 SBB에 로그인한 채로 이상한 사이트를 열었어요. 그 사이트 안에 "SBB로 `POST /question/modify/3`(내 질문 수정)을 보내는 숨은 폼"이 있다면? 브라우저는 SBB의 로그인 정보(세션 쿠키)를 자동으로 함께 보내기 때문에, **서버는 내가 직접 보낸 요청인 줄 알고 실행해 버려요.**

> ✉️ **비유**: 누군가 **내 이름으로 위조한 편지**를 회사에 보내는 것과 같아요. 회사는 "봉투에 직원 이름이 있으니 진짜겠지" 하고 처리해 버리죠.

### 막는 방법: CSRF 토큰
서버는 <strong>우리 사이트의 폼을 보여 줄 때마다 예측할 수 없는 비밀 값(토큰)</strong>을 폼 안에 몰래 넣어 줘요. 그리고 POST 요청이 오면 "그 토큰이 같이 왔는지, 맞는 값인지"를 검사해요.
나쁜 사이트는 이 토큰 값을 알 수 없기 때문에, 위조한 요청은 토큰 검사에서 걸려요.

> ✉️ 비유를 이어 가면, 회사가 진짜 직원에게만 **매번 바뀌는 비밀 도장**을 나눠 주고, 도장이 없는 편지는 처리하지 않는 거예요.

![그림 3. CSRF 토큰: 진짜 폼은 통과, 위조된 요청은 403](img/03-csrf.svg)

그림에서 위아래 두 요청이 **같은 서버**로 가는데, 차이는 "토큰 O / 토큰 X" 하나뿐인 걸 보세요. 로그인 쿠키는 둘 다 자동으로 붙어서 구분이 안 되니까, 토큰으로 진짜와 가짜를 가려요.

이 코드가 하는 일: 폼 안에 CSRF 토큰을 hidden 입력칸으로 넣어 POST할 때 함께 보내요. (`login.html`과 `signup.html`에 있어요.)

```html
<input type="hidden" th:name="${_csrf.parameterName}" th:value="${_csrf.token}">
```

1. `type="hidden"`: 화면에는 보이지 않는 입력칸이에요.
2. `th:name="${_csrf.parameterName}"`: 토큰의 이름표예요. 기본값은 `_csrf`예요.
3. `th:value="${_csrf.token}"`: 서버가 만들어 준 실제 토큰 값이에요.

### 꼭 기억할 사실들
1. 스프링 시큐리티는 **기본으로 CSRF 보호가 켜져 있어요.** `SecurityConfig`의 `csrf.disable()`이 주석 처리되어 있으니 SBB도 켜져 있어요.
2. 토큰 **없이** (또는 틀린 토큰으로) POST를 보내면 **403 Forbidden**(접근 금지)이 나요.
3. **GET 요청은 검사하지 않아요.** GET은 원래 "조회"용이라 데이터를 바꾸지 않는다고 보기 때문이에요.
4. `th:action`을 쓴 폼은 Thymeleaf가 이 hidden 토큰을 **자동으로** 넣어 줘요. `login.html`, `signup.html`은 직접 한 번 더 써 둔 것이라, 수동으로 쓴 이 코드도 시험용으로 꼭 알아 두세요.
5. CSRF가 켜져 있으면 시큐리티 기본 로그아웃(`http.logout(...)`, 주소 `/logout`)도 **POST + 토큰**으로 보내야 동작해요. 링크 클릭(GET)으로는 안 돼요. 그래서 교수님 코드는 `GET /member/logout`을 컨트롤러에 따로 만들어 두었어요 (Day 3).

### 왜 끄지 않고 켜 두나요?
`csrf.disable()`을 하면 토큰을 신경 쓰지 않아도 되니 개발은 편해요. 하지만 그만큼 위 공격에 그대로 노출돼요. 그래서 폼을 쓰는 웹 서비스는 켜 두는 것이 기본이에요.

#### ✋ 확인 질문
CSRF 보호가 켜진 상태에서 회원가입 폼의 hidden `_csrf` 줄을 지우고 `th:action`도 쓰지 않은 채 POST로 보내면 어떻게 될까요?
<details><summary>정답 보기</summary>
토큰이 없으니 시큐리티의 CSRF 검사에서 막혀 <b>403 Forbidden</b>이 나요. 컨트롤러의 회원가입 메서드는 실행되지 않아요.
</details>

---

## 6. 비밀번호 암호화: `BCryptPasswordEncoder`

### 비밀번호를 그대로 저장하면 안 되나요?
DB에 `1234`처럼 비밀번호 원문(평문)을 그대로 저장했다가 DB가 유출되면, 모든 사용자의 비밀번호가 그대로 털려요. 사람들은 여러 사이트에서 같은 비밀번호를 쓰니까 피해가 다른 사이트로도 번지죠. 그래서 비밀번호는 **절대 평문으로 저장하지 않아요.**

### 새 용어: 해시
<strong>해시(Hash)</strong>는 어떤 값을 넣으면 정해진 규칙으로 뒤섞어 **알아볼 수 없는 문자열**을 만들어 내는 것인데, **거꾸로 되돌릴 수 없어요(단방향).**

> 🥤 **비유**: 과일을 **믹서기**에 갈면 주스가 되지만, 주스를 다시 원래 사과로 되돌릴 수는 없죠.

### 새 용어: salt
<strong>salt(솔트)</strong>는 해시를 만들기 전에 비밀번호에 섞는 **랜덤한 값**이에요. BCrypt는 해시를 만들 때마다 salt를 새로 랜덤하게 만들어 섞어요.

> 🧂 비유를 이어 가면, 갈 때마다 **랜덤한 양념**을 조금씩 넣는 거예요. 같은 사과를 갈아도 매번 맛(결과)이 달라져요.

그 결과 **같은 비밀번호 `1234`를 두 번 encode해도 매번 다른 해시가 나와요.** BCrypt 해시는 `$2a$10$...`처럼 생긴 약 60글자의 문자열이고, 그 안에 salt가 함께 들어 있어요.

### 그럼 로그인할 때 어떻게 비교하나요? `encode`와 `matches`
- **`encode(평문)`**: 평문을 해시로 바꿔요. **회원가입해서 저장할 때** 써요.
- **`matches(평문, 저장된 해시)`**: 입력한 평문이 저장된 해시와 맞는지 `true`/`false`로 알려 줘요. 저장된 해시 안에서 salt를 꺼내 같은 방식으로 다시 섞어 비교해요. **로그인할 때** 써요. (Day 3에서 보겠지만, 로그인할 때 이 비교는 시큐리티가 대신 해 줘요.)

`decode` 같은 "되돌리기" 메서드는 **없어요.** 그리고 매번 결과가 다르니까 `encode(입력값).equals(저장된해시)`로 비교하면 **항상 false**가 나와요. 그래서 꼭 `matches`를 써야 해요.

![그림 4. BCrypt: 저장은 encode, 비교는 matches](img/04-bcrypt.svg)

그림 ①에서 같은 `"1234"`가 salt A, salt B 때문에 **서로 다른 해시**가 되는 걸 보세요. 그래서 ②의 마지막 줄처럼 `equals`로 비교하면 항상 false이고, 비교는 반드시 `matches`로 해요.

### 어떻게 등록하고 쓰나요?
이 코드가 하는 일: BCrypt 암호화 도구를 빈으로 등록해요.

```java
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}
```

1. 반환 타입은 인터페이스인 `PasswordEncoder`예요. 실제 객체는 `BCryptPasswordEncoder`예요.
2. 빈으로 등록했으니 다른 클래스에서 `private final PasswordEncoder passwordEncoder;`라고만 쓰면 스프링이 넣어 줘요. `MemberService`가 바로 이렇게 받아 써요 (7장 5단계).

#### ✋ 확인 질문
회원 A와 B가 똑같이 비밀번호를 `1234`로 가입했어요. DB의 password 컬럼에 저장된 값은 같을까요?
<details><summary>정답 보기</summary>
달라요. BCrypt는 encode할 때마다 랜덤 salt를 섞기 때문이에요. 그래서 비교는 반드시 <code>matches(평문, 해시)</code>로 해요.
</details>

---

## 7. 회원가입: 버튼을 누르면 데이터가 어디로 가나요?

이번 장은 단계별로 따라가요. 각 단계마다 **무엇이 들어오고 → 누가 → 무엇을 하고 → 무엇을 넘기는지**에 집중하세요.

![그림 5. 회원가입 1~7단계: 데이터가 가는 길](img/05-signup-flow.svg)

먼저 그림으로 전체 지도를 보고 시작해요. 왼쪽 세로줄이 정상 흐름이고, 오른쪽 빨간 상자는 "문제가 있으면 가입 화면으로 되돌아가는" 갈림길이에요. 아래 1~7단계 설명을 읽으면서 지금 그림의 어디쯤인지 계속 확인하세요.

### 1단계: 빈 가입 폼 보여 주기 (GET `/member/signup`)
이 코드가 하는 일: 빈 `MemberDto`를 만들어 회원가입 화면에 넘겨줘요.

```java
@GetMapping("/signup")
public String signup(MemberDto memberDto) {
    return "member/signup";
}
```

1. 파라미터에 `MemberDto memberDto`만 적어 두면, 스프링이 **값이 비어 있는 MemberDto 객체를 만들어** 모델에 `memberDto`라는 이름으로 자동으로 담아 줘요. (클래스 이름의 첫 글자를 소문자로 바꾼 이름이에요.)
2. `return "member/signup"`: `templates/member/signup.html`을 그려요.

- **들어오는 것**: 그냥 GET 요청 (데이터 없음)
- **누가**: `MemberController.signup`
- **넘기는 것**: 비어 있는 `memberDto` → 화면 (여기서 "빈"은 2장의 빈(Bean)이 아니라 "비어 있다"는 뜻이에요)

화면 쪽에서는 이 `memberDto`를 폼과 연결해요.

```html
<form th:action="@{/member/signup}" th:object="${memberDto}" method="post">
    <input type="text" th:field="*{username}" id="username" class="form-control">
    <p th:if="${#fields.hasErrors('username')}" th:errors="*{username}" class="fieldError"></p>
```

1. `th:object="${memberDto}"`: 이 폼은 `memberDto` 객체와 짝이라는 뜻이에요.
2. `th:field="*{username}"`: `memberDto.username`과 이 입력칸을 연결해요. `name="username"`, `id`, `value`를 자동으로 만들어 줘요.
3. `#fields.hasErrors('username')` / `th:errors`: 검증에 실패했을 때 그 필드의 에러 메시지를 보여 줘요 (3단계).

### 2단계: 폼 전송과 바인딩 (POST `/member/signup`)
사용자가 칸을 채우고 회원가입 버튼을 누르면, 브라우저가 `username=kim&password1=...&email=...`처럼 **name=값** 묶음을 CSRF 토큰과 함께 POST로 보내요.

#### 새 용어: 바인딩
<strong>바인딩(Binding)</strong>은 요청에 들어 있는 `name=값`들을 **같은 이름의 객체 필드에 자동으로 채워 넣는 것**이에요.

> 📮 **비유**: 우체국 직원이 편지 봉투의 **이름표를 보고 같은 이름의 우편함에 쏙쏙** 넣어 주는 것과 같아요. `username`이라는 이름표가 붙은 값은 `MemberDto`의 `username` 칸으로 들어가요.

이 코드가 하는 일: 전송된 값을 MemberDto로 받고 → 검사하고 → 문제없으면 저장을 맡겨요.

```java
@PostMapping("/signup")
public String signup(@Valid MemberDto memberDto,
                     BindingResult bindingResult,
                     Model model) {
    log.info("====== memberDto={}", memberDto);

    if(bindingResult.hasErrors()) {
        return "member/signup";
    }

    if(!memberDto.getPassword1().equals(memberDto.getPassword2())) {
        bindingResult.rejectValue("password2",
                "passwordIncorrect", "2개의 패스워드가 일치하지 않습니다.");
        return "member/signup";
    }

    try {
        memberService.createMember(memberDto);
    } catch (DataIntegrityViolationException e){
        e.printStackTrace();
        model.addAttribute("errorMsg","이미 등록된 사용자 입니다.");
        return "member/signup";
    } catch (Exception e) {
        e.printStackTrace();
        bindingResult.reject("errorMsg", e.getMessage());
        return "member/signup";
    }

    return "redirect:/";
}
```

이 메서드 하나에 3~7단계가 모두 들어 있어요. 차례로 풀어 볼게요.

### 3단계: `@Valid`로 입력값 검사, 결과는 `BindingResult`에
- **들어오는 것**: 바인딩이 끝난 `memberDto`
- **누가**: `@Valid`가 `MemberDto` 필드 위의 검증 어노테이션을 하나씩 검사해요
- **넘기는 것**: 검사 결과(어느 필드가 왜 틀렸는지) → `bindingResult`

#### 새 용어: BindingResult
**BindingResult**는 바인딩과 검증 과정에서 생긴 **에러들을 모아 두는 성적표**예요. `hasErrors()`로 "하나라도 틀린 게 있나?"를 물어볼 수 있어요.

> 📝 **비유**: 시험지를 채점한 뒤 **틀린 문항에 빨간 표시를 해 둔 채점표**예요. 선생님(컨트롤러)은 이 채점표를 보고 "다시 풀어 와"라고 돌려보낼지 정해요.

`MemberDto`에 붙은 검증 어노테이션들이에요.

```java
@NotEmpty(message = "사용자 ID는 필수 항목입니다.")
@Size(min = 3, max = 30, message = "사용자ID는 3~30자로 입력하세요.")
private String username;

@NotEmpty(message = "비밀번호는 필수 항목입니다.")
@Size(min = 4, message = "비밀번호는 4자 이상이어야 합니다.")
private String password1;

@NotEmpty(message = "비밀번호 확인은 필수 항목입니다.")
private String password2;

@NotEmpty(message = "이메일은 필수 항목입니다.")
@Email(message = "올바른 이메일 형식이 아닙니다.")
private String email;

@NotNull(message = "성별을 선택하세요.")
private Gender gender;

@NotNull(message = "학과를 선택하세요.")
private Department department;

// 등록 확인(체크박스): 미체크 시 null 이므로 Boolean 권장
@AssertTrue(message = "등록(이용) 확인에 동의해야 가입할 수 있습니다.")
private Boolean registration;
```

1. `@NotEmpty`: 문자열이 null이 아니고 **빈 문자열 `""`도 아니어야** 해요. 아이디·비밀번호·이메일처럼 "꼭 뭔가 입력해야 하는 글자"에 써요.
2. `@Size(min = 3, max = 30)`: 글자 수 범위예요. 아이디는 3~30자, 비밀번호는 4자 이상이에요.
3. `@Email`: 이메일 형식(`a@b.com` 모양)인지 검사해요.
4. `@NotNull`: **null만 아니면** 통과해요. 성별·학과는 enum(정해진 값 중 하나)이라 "빈 문자열" 개념이 없으니, 선택했는지(null이 아닌지)만 봐요.
5. `@AssertTrue`: 값이 **true여야** 통과해요. "등록 확인" 체크박스처럼 **반드시 체크해야 하는 동의 항목**에 써요. Thymeleaf의 `th:field` 체크박스는 숨은 표시값(`_registration`)을 함께 보내 주고, 스프링은 체크가 안 된 걸 보고 값을 **false**로 채워요. 그래서 체크 안 하면 여기서 걸려요.
   - ⚠️ 함정: 교수님 코드 주석에는 "미체크 시 null"이라고 적혀 있지만, `th:field`를 쓰면 실제로는 false예요. 그리고 만약 정말 **null이면 `@AssertTrue`는 통과**시켜요(`@NotNull`·`@NotEmpty`·`@NotBlank` 말고는 대부분의 검증 어노테이션이 null을 "검사 안 함 = 통과"로 봐요). null까지 막으려면 `@NotNull`을 함께 붙여야 해요.
6. `message = "..."`: 실패했을 때 화면의 `th:errors` 자리에 보일 문장이에요.

#### `@Valid` 바로 다음에 `BindingResult`가 와야 해요
파라미터 순서가 `(@Valid MemberDto memberDto, BindingResult bindingResult, ...)`인 데는 이유가 있어요. 스프링은 **`@Valid` 파라미터 바로 다음 자리**에 있는 `BindingResult`에 그 객체의 검사 결과를 담아요.
만약 `BindingResult`를 **빼면**? 검증에 실패했을 때 담아 둘 곳이 없으니 스프링이 그냥 **400 에러**를 내 버려요. 그러면 "아이디는 3자 이상이에요" 같은 친절한 메시지를 보여 줄 기회도 사라지죠.
`BindingResult`를 `@Valid` 객체 **앞**처럼 엉뚱한 자리에 두면, 스프링이 "어느 객체의 결과인지 모르겠다"며 실행 중 에러(`IllegalStateException`)를 내요. 어느 쪽이든 화면에 메시지를 못 보여 줘요.

#### 실패하면 어떻게 되나요?
`bindingResult.hasErrors()`가 true면 `return "member/signup"`으로 가입 화면을 **다시** 그려요. 이때 `memberDto`에는 사용자가 입력했던 값이 그대로 남아 있어서, 화면에 값이 채워진 채로 에러 메시지만 추가로 보여요. 사용자가 처음부터 다시 입력할 필요가 없어요.

### 4단계: 비밀번호 확인 비교와 `rejectValue`
- **들어오는 것**: 검증을 통과한 `memberDto`
- **누가**: 컨트롤러의 `if`문
- **하는 일**: `password1`과 `password2`가 같은지 비교해요. 이건 "필드 두 개를 서로 비교"하는 거라 어노테이션 하나로는 검사하기 어려워서 직접 코드로 써요.
- **넘기는 것**: 다르면 `password2` 칸에 에러를 붙여 화면으로 돌려보내요

```java
bindingResult.rejectValue("password2", "passwordIncorrect", "2개의 패스워드가 일치하지 않습니다.");
```

1. 첫 번째 값 `"password2"`: 에러를 붙일 **필드 이름**이에요. 그래서 화면의 password2 칸 아래(`th:errors="*{password2}"`)에 메시지가 떠요.
2. 두 번째 값 `"passwordIncorrect"`: 에러 코드(에러의 종류 이름)예요.
3. 세 번째 값: 화면에 보여 줄 기본 메시지예요.

비슷한 메서드와 구분해 두세요.
- **`rejectValue(필드, 코드, 메시지)`**: **특정 필드 하나**에 에러를 붙여요.
- **`reject(코드, 메시지)`**: 특정 필드가 아니라 <strong>폼 전체(전역)</strong>에 에러를 붙여요. 위 코드의 마지막 `catch (Exception e)`에서 쓰고 있어요.

`rejectValue`는 채점표(BindingResult)에 빨간 표시를 추가할 뿐이에요. 예외를 던지거나 DB를 건드리지 않아요.

### 5단계: 서비스에서 암호화하고 저장하기
- **들어오는 것**: 모든 검사를 통과한 `memberDto`
- **누가**: `MemberService.createMember`
- **하는 일**: DTO를 엔티티로 옮겨 담으면서, 비밀번호를 BCrypt로 해시해요
- **넘기는 것**: `Member` 엔티티 → `memberRepository.save()` → DB INSERT

```java
public void createMember(@Valid MemberDto memberDto) {
    Member member = Member.builder()
            .username(memberDto.getUsername())
            .password(passwordEncoder.encode(memberDto.getPassword1()))
            .email(memberDto.getEmail())
            .gender(memberDto.getGender())
            .department(memberDto.getDepartment())
            .registration(memberDto.getRegistration())
            .build();

    memberRepository.save(member);
}
```

1. `Member.builder()...build()`: 화면용 객체(`MemberDto`)의 값을 DB용 객체(`Member` 엔티티)로 옮겨 담아요. DTO에는 `password1`, `password2`가 둘 다 있지만, 엔티티에는 `password` 하나만 있어요.
2. `passwordEncoder.encode(memberDto.getPassword1())`: **여기서 평문 비밀번호가 BCrypt 해시로 바뀌어요.** `matches`가 아니라 `encode`예요. 저장할 때니까요. 6장에서 등록한 `PasswordEncoder` 빈을 주입받아 쓰는 거예요.
3. `memberRepository.save(member)`: INSERT 쿼리가 실행되어 DB에 저장돼요. DB의 password 컬럼에는 `1234`가 아니라 `$2a$10$...` 같은 해시가 들어가요.

### 6단계: 중복 가입은 DB가 막아요: `DataIntegrityViolationException`
- **들어오는 것**: 이미 있는 이메일로 가입하려는 요청
- **누가**: DB의 unique 제약 조건 → 스프링이 예외로 바꿔 줌
- **넘기는 것**: `DataIntegrityViolationException` → 컨트롤러의 `catch`

먼저 `Member` 엔티티를 볼게요.

```java
@Column(nullable = false)
private String username;                // 이름

private String password;                // 비밀번호

@Column(unique = true, nullable = false)
private String email;                   // 이메일

@Enumerated(EnumType.STRING)
@Column(nullable = false, length = 20)
private Gender gender;                  // 성별
```

1. `username`: `nullable = false`(비어 있으면 안 됨)만 있고 **unique는 없어요.** 그래서 교수님 코드에서는 이메일만 다르면 같은 아이디로 또 가입할 수 있어요. (내 `Spring_A`에서는 username에도 `unique = true`를 추가했어요. 시험은 교수님 코드 기준으로 생각하세요.)
2. `email`: <strong>`unique = true`</strong>예요. DB 테이블에 "이 컬럼은 값이 겹치면 안 된다"는 제약이 걸려요.
3. `@Enumerated(EnumType.STRING)`: enum을 `"MALE"`처럼 **이름 문자열**로 저장해요. 기본값인 `ORDINAL`은 enum의 순서 번호(0, 1, 2...)로 저장하는데, 나중에 enum 중간에 값을 추가하면 번호가 밀려서 기존 데이터의 의미가 바뀌어 버려요. 그래서 STRING을 써요.

이미 있는 이메일로 저장하려고 하면, DB가 INSERT를 거부하고 스프링이 그 오류를 **`DataIntegrityViolationException`**(데이터 무결성 위반 예외)으로 바꿔 던져요. 컨트롤러의 `catch`가 이걸 받아서 `model.addAttribute("errorMsg", "이미 등록된 사용자 입니다.")`를 담고 가입 화면을 다시 그려요. 화면의 스크립트가 이 `errorMsg`를 `alert` 창으로 띄워요.

왜 DB에서 막나요? 자바 코드로 "이미 있는지 조회 → 없으면 저장"을 하더라도, 아주 짧은 순간에 두 요청이 동시에 들어오면 둘 다 "없음"으로 보고 둘 다 저장될 수 있어요. **DB의 unique 제약은 그런 경우까지 확실하게 막아 줘요.**

### 7단계: 성공하면 리다이렉트
- 모든 단계를 통과하면 `return "redirect:/"`로 브라우저에게 "메인 화면(`/`)으로 새로 요청해"라고 응답해요. (내 `Spring_A`는 `redirect:/member/login`으로 바꿔서 가입 후 바로 로그인 화면으로 가요.)
- 왜 화면을 바로 그리지 않고 리다이렉트할까요? 가입 직후 화면에서 사용자가 새로고침을 누르면, 리다이렉트를 안 했을 경우 **같은 POST가 다시 전송되어** 가입 시도가 한 번 더 일어나요. 리다이렉트하면 마지막 요청이 GET `/`이 되니까 새로고침해도 안전해요.

### 회원가입 전체 흐름 한 줄 요약
**빈 폼(GET) → name=값 POST(+CSRF) → MemberDto로 바인딩 → `@Valid` 검사(결과는 BindingResult) → 비밀번호 확인(`rejectValue`) → 서비스에서 `encode` 후 `save` → (중복이면 `DataIntegrityViolationException`) → `redirect:/`**

#### ✋ 확인 질문
교수님 코드에서 `DataIntegrityViolationException`이 나서 "이미 등록된 사용자 입니다." 알림이 뜨는 경우는, 아이디가 겹칠 때일까요, 이메일이 겹칠 때일까요?
<details><summary>정답 보기</summary>
<b>이메일</b>이 겹칠 때예요. 교수님 코드의 <code>Member</code>에서 <code>unique = true</code>는 <code>email</code>에만 있어요. username에는 unique 제약이 없어서 아이디가 같아도 이메일이 다르면 가입돼요.
</details>

---

## 8. 시험 직전 요약

> **한 줄 핵심:** 스프링 시큐리티 = 컨트롤러 앞의 검문소(필터 체인). 막힌 요청은 컨트롤러까지 가지 못한다.

#### ① SecurityConfig 뼈대

| 무엇 | 답 |
|---|---|
| 설정 클래스에 붙는 것 | @Configuration + @EnableWebSecurity |
| 보안 규칙을 만드는 곳 | **@Bean** 메서드가 SecurityFilterChain을 반환 |
| CSRF 기본값 | 켜짐 (ON) |

#### ② URL 규칙: authorizeHttpRequests

| 규칙 | 뜻 |
|---|---|
| 검사 순서 | 위에서부터, **처음 맞는 규칙 하나만** 적용 |
| permitAll() | 누구나 |
| authenticated() | 로그인한 사람만 |
| anyRequest() | 나머지 전부 → **반드시 맨 마지막** |
| 목록에 없는 `/answer/**` | anyRequest().authenticated() → 비로그인은 로그인 페이지로 |
| `/css/**`, `/js/**`를 여는 이유 | 로그인 전 화면에도 CSS/JS가 필요해서 |

#### ③ formLogin 설정

| 설정 | 뜻 |
|---|---|
| loginPage | 로그인 **화면** 주소 |
| loginProcessingUrl | 로그인 **처리(POST)** 주소. 안 적으면 loginPage와 같음 |
| defaultSuccessUrl | 성공하면 이동 (원래 가려던 곳이 있으면 그곳) |
| failureUrl | 실패하면 이동 |
| usernameParameter / passwordParameter | 폼 input의 **name** |

POST /member/login은 **시큐리티 필터가 처리**해요. 컨트롤러에는 GET만 있어요.

#### ④ CSRF

| 상황 | 결과 |
|---|---|
| POST 폼에 _csrf 토큰이 없음 | **403** |
| GET 요청 | 검사 안 함 |
| th:action 사용 | 토큰 자동 삽입 |
| 시큐리티 기본 로그아웃 /logout | POST로만 동작 |

#### ⑤ BCrypt

| 언제 | 메서드 |
|---|---|
| 저장할 때 | encode(평문) |
| 비교할 때 | matches(평문, 해시) |

같은 평문도 salt 때문에 해시가 **매번 다르고**, 원래 비밀번호로 되돌릴(decode) 수 없어요.

#### ⑥ 회원가입 흐름

```text
폼 제출 → MemberDto에 바인딩 → @Valid 검증
 → BindingResult (반드시 @Valid 바로 다음 자리)
 → 에러면 rejectValue(필드 에러) / reject(전역 에러) → 폼 다시 보여 주기
 → passwordEncoder.encode → save
 → 이미 있는 email이면 DataIntegrityViolationException (교수님 코드는 email만 unique)
```

#### ⑦ 검증 어노테이션

| 어노테이션 | 용도 |
|---|---|
| @NotEmpty | 문자열 필수 |
| @Size | 길이 제한 |
| @Email | 이메일 형식 |
| @NotNull | enum 같은 값의 null 금지 |
| @AssertTrue | 동의 체크박스. 미체크 = false라서 걸림 (null은 통과) |
| @Enumerated(EnumType.STRING) | enum을 **이름**으로 저장 (ORDINAL은 순서 번호라 위험) |

#### ⑧ 자주 나오는 함정

| ❌ 틀린 생각 | ✅ 맞는 답 |
|---|---|
| anyRequest()를 맨 앞에 둔다 | 맨 마지막 |
| 로그인 POST는 컨트롤러가 처리 | 시큐리티 필터가 처리 |
| CSRF 토큰이 없으면 로그인 페이지로 | **403** |
| 저장된 해시는 decode로 복원 | 복원 불가, matches로 비교 |
| BindingResult는 아무 자리나 | @Valid 바로 다음. 빼면 400, 다른 자리면 IllegalStateException |

📖 공식 문서: https://docs.spring.io/spring-security/reference/servlet/authorization/authorize-http-requests.html

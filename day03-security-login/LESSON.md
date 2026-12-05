# Day 3 — 스프링 시큐리티 ②: 로그인 흐름, 권한, "지금 로그인한 사람은 누구?"

> ⏱ 천천히 읽으면 35~40분이에요. 각 섹션 끝의 ✋ 확인 질문은 **답을 열기 전에 꼭 스스로 먼저 말해 보세요.**
> 교재 코드: `SBB_2026`의 `MemberService`, `MemberRole`, `MemberController`, `QuestionController`, `AnswerController`, `fragments/header.html`, `question/detail.html`, `audit/*`

---

## 0. 오늘 무엇을 배우나요?

Day 2에서는 "어떤 주소는 열어 두고, 어떤 주소는 잠근다"는 **설정**을 배웠어요.
오늘은 그 설정이 실제로 돌아가는 모습을 따라가 볼 거예요. 질문은 딱 세 가지예요.

1. 로그인 버튼을 누르면, 그 아이디·비밀번호는 **어디를 거쳐서** 확인되나요?
2. 로그인에 성공한 뒤, 서버는 다음 요청에서 **"이 사람은 로그인한 사람"이라는 걸 어떻게 기억**하나요?
3. 컨트롤러와 화면에서는 <strong>"지금 로그인한 사람이 누구인지"</strong>를 어떻게 꺼내 쓰나요?

시작하기 전에 꼭 구분해야 하는 두 단어가 있어요.

- **인증(Authentication)**: "당신이 누구인지 확인하는 것"이에요. 아이디와 비밀번호를 확인하는 과정이 인증이에요.
- **인가(Authorization)**: "확인된 당신이 이 일을 해도 되는지 허락하는 것"이에요. 로그인한 사람만 글을 쓸 수 있게 하는 게 인가예요.

비유로 보면 이래요. 회사 건물 1층 보안 데스크에서 **신분증을 보여 주고 출입증을 받는 것**이 인증이에요. 그 출입증으로 **몇 층까지 들어갈 수 있는지**가 인가예요. 오늘 1번 섹션은 인증, 2~3번 섹션은 인가, 4번 섹션부터는 인증된 정보를 꺼내 쓰는 이야기라고 생각하면 돼요.

---

## 1. 로그인 버튼을 누르면 일어나는 일 (★ 가장 중요)

### 먼저 등장인물을 소개할게요

로그인 과정에는 스프링 시큐리티가 미리 만들어 둔 부품이 여러 개 나와요. 처음 보면 이름이 길어서 겁나는데, 건물 보안 데스크에 빗대면 쉬워요.

- **로그인 처리 필터** (`UsernamePasswordAuthenticationFilter`)
  컨트롤러보다 **먼저** 요청을 가로채서, 로그인 폼에서 아이디와 비밀번호를 꺼내는 부품이에요. 비유하면 **출입구에서 방문자를 맞이하는 안내 직원**이에요.
- **AuthenticationManager** (인증 관리자)
  "이 아이디·비밀번호가 맞는지 확인해 주세요"라는 요청을 받아서, 실제로 확인할 담당자에게 넘기는 부품이에요. 비유하면 **보안 데스크 팀장**이에요. 일을 받아서 담당자에게 배분해요.
- **UserDetailsService**
  "이 아이디를 가진 회원 정보를 가져와 주세요"라는 일을 하는 **인터페이스**예요. 비유하면 **회원 명부를 찾아 주는 직원**이에요. 회원 명부가 어디 있는지(우리 DB의 member 테이블)는 스프링이 모르기 때문에, **이 부분만 우리가 직접 구현**해요. 그게 `MemberService`예요.
- **UserDetails**
  UserDetailsService가 찾아서 돌려주는 <strong>"회원 정보 카드"</strong>의 규격이에요. 아이디, (암호화된) 비밀번호, 권한 목록이 들어 있어요. 스프링 시큐리티는 우리 `Member` 엔티티를 모르기 때문에, 반드시 이 규격에 맞춰서 돌려줘야 해요.
- **PasswordEncoder**
  Day 2에서 배운 BCrypt예요. 입력한 비밀번호와 DB에 저장된 암호문이 맞는지 `matches()`로 비교해요.
- **SecurityContext** (보안 컨텍스트)
  "지금 이 요청을 보낸 사람은 누구이고, 무슨 권한이 있는가"를 담아 두는 **보관함**이에요. 비유하면 **목에 거는 출입증**이에요. 로그인에 성공하면 여기에 출입증이 들어가요.

이제 로그인 버튼을 누른 순간부터 한 단계씩 따라가 볼게요. 먼저 전체 지도를 한 장으로 보고 시작해요.

![그림 1. 로그인 버튼을 누르면 일어나는 일](img/01-login-flow.svg)

그림에서 **주황색 ⑤번 상자**가 아이디·비밀번호를 확인하는 과정에서 우리가 작성한 유일한 코드예요. ②~④, ⑥, ⑦-A의 처리는 전부 스프링 시큐리티가 알아서 해 줘요. (①의 로그인 폼 화면과, ⑦-B에서 에러 화면을 보여 주는 `loginError()`는 우리가 만든 화면·컨트롤러예요.) 아래 1~8단계를 읽으면서 지금 그림의 몇 번 상자를 읽고 있는지 계속 확인하세요.

### 1단계: 브라우저가 로그인 폼을 보낸다

사용자가 `login.html`에 아이디와 비밀번호를 입력하고 로그인 버튼을 누르면, 브라우저가 서버로 POST 요청을 보내요. 이 폼이 정확히 무엇을 보내는지 코드로 볼게요 (`div`, `label` 등은 생략했어요).

```html
<form th:action="@{/member/login}"  method="post">
    <input type="text" name="username" id="username" class="form-control">
    <input type="password" name="password" id="password" class="form-control">
    <button class="btn btn-primary">로그인</button>
    <input type="hidden" th:name="${_csrf.parameterName}" th:value="${_csrf.token}">
</form>
```

1. `th:action="@{/member/login}"`, `method="post"`: **POST /member/login**으로 보낸다는 뜻이에요.
2. `name="username"`: 입력한 아이디가 `username`이라는 이름표를 달고 전송돼요. Day 2의 `usernameParameter("username")`과 이름이 같아야 시큐리티가 꺼낼 수 있어요.
3. `name="password"`: 비밀번호는 `password`라는 이름표로 전송돼요. 이때는 아직 **암호화되지 않은 평문**이에요.
4. `_csrf` hidden input: Day 2에서 배운 CSRF 토큰이에요. 요청에 이 토큰이 없으면 다음 단계로 가지도 못하고 403이 나요. (Day 2에서 본 것처럼 `th:action`을 쓴 폼은 Thymeleaf가 이 토큰을 **자동으로** 넣어 줘요. 그래서 교수님이 직접 쓴 이 줄은 사실 중복이고, 이 줄만 지워도 403이 나지는 않아요.)

- **들어오는 것**: `username=hong`, `password=1234`, `_csrf=(토큰)`
- **다음으로 넘기는 것**: 이 POST 요청 전체가 서버의 시큐리티 필터들에게 가요.

여기서 정말 중요한 사실이 하나 있어요. **`MemberController`에는 `@PostMapping("/login")`이 없어요.** GET으로 로그인 화면을 보여 주는 메서드만 있어요. 그럼 POST는 누가 받을까요? 바로 다음 단계의 필터예요. Day 2에서 `loginPage("/member/login")`을 지정했기 때문에, 시큐리티가 "그 주소로 오는 POST는 내가 로그인 처리할게"라고 미리 맡아 둔 거예요.

### 2단계: CSRF 필터가 토큰을 확인한다

- **들어오는 것**: POST 요청
- **누가**: 시큐리티의 CSRF 필터
- **하는 일**: 요청에 들어 있는 `_csrf` 토큰이 서버가 발급한 값과 같은지 확인해요.
- **다음으로 넘기는 것**: 맞으면 요청을 그대로 다음 필터로 보내요. 틀리거나 없으면 여기서 **403 Forbidden**으로 끝나요.

### 3단계: 로그인 처리 필터가 아이디·비밀번호를 꺼낸다

- **들어오는 것**: CSRF 검사를 통과한 POST /member/login 요청
- **누가**: 로그인 처리 필터(`UsernamePasswordAuthenticationFilter`)
- **하는 일**: 요청에서 `username`과 `password` 값을 꺼내서, **"아직 확인되지 않은 로그인 시도"** 객체를 만들어요. 이 시점에서는 아직 아무것도 확인하지 않았어요. 방문자가 "저 홍길동인데요" 하고 이름을 말한 상태예요.
- **다음으로 넘기는 것**: 이 "확인 전" 객체를 AuthenticationManager에게 넘기면서 "확인해 주세요"라고 부탁해요.

### 4단계: AuthenticationManager가 담당자에게 확인을 맡긴다

- **들어오는 것**: 확인 전 로그인 시도 (아이디 + 평문 비밀번호)
- **누가**: AuthenticationManager. Day 2의 `SecurityConfig`에 `@Bean`으로 등록되어 있던 그 부품이에요. (그 `@Bean`이 없어도 폼 로그인은 시큐리티가 내부에서 만든 AuthenticationManager로 똑같이 동작해요.)
- **하는 일**: 직접 확인하지 않고, "아이디·비밀번호 방식 로그인"을 담당하는 내부 담당자(`DaoAuthenticationProvider`)에게 일을 맡겨요. 이 담당자는 두 가지를 해요. ① 회원 명부에서 그 아이디의 회원을 찾아오고, ② 비밀번호를 비교해요.
- **다음으로 넘기는 것**: ①을 하기 위해 **우리가 만든 `MemberService.loadUserByUsername(아이디)`를 호출**해요.

### 5단계: ★ 우리가 만든 `loadUserByUsername`이 회원을 찾는다

아이디·비밀번호를 확인하는 과정에서 **우리가 직접 작성한 코드는 이 메서드 하나뿐**이에요. 이 메서드가 하는 일은 "아이디를 받아서, 그 회원을 DB에서 찾고, 시큐리티가 이해하는 `UserDetails` 카드로 바꿔서 돌려주는 것"이에요.

```java
@Service
@RequiredArgsConstructor
public class MemberService implements UserDetailsService {

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        Optional<Member> loginMember = memberRepository.findByUsername(username);
        if(loginMember.isEmpty()){
            throw new UsernameNotFoundException("해당 사용자를 찾을 수 없습니다." + username);
        }
        Member member = loginMember.get();

        // 권한
        List<GrantedAuthority> authorities = new ArrayList<>();
        if("admin".equals(username)){
            authorities.add(new SimpleGrantedAuthority(MemberRole.ADMIN.getValue()));
        } else {
            authorities.add(new SimpleGrantedAuthority(MemberRole.USER.getValue()));
        }
        return new User(member.getUsername(), member.getPassword(), authorities);
    }
}
```

1. `implements UserDetailsService`: "저는 회원 명부 담당자 규격을 지킵니다"라는 선언이에요. 그리고 `@Service`로 스프링 빈에 등록되어 있어요. 그래서 시큐리티가 회원 명부 담당자를 찾을 때 **자동으로 이 클래스를 사용**해요. 우리가 어디에 연결해 줄 필요가 없어요.
2. `loadUserByUsername(String username)`: 3단계에서 폼에서 꺼낸 아이디(예: `"hong"`)가 파라미터로 들어와요. **비밀번호는 들어오지 않아요.** 이 메서드는 회원을 찾기만 해요.
3. `memberRepository.findByUsername(username)`: DB에서 `select ... from member where username = 'hong'`이 실행돼요. 결과가 없을 수도 있어서 `Optional<Member>`로 받아요.
4. `if(loginMember.isEmpty())` → `throw new UsernameNotFoundException(...)`: 그런 아이디가 없으면 이 예외를 던져요. **시험 포인트**: 이름이 `UsernameNotFoundException`이에요. 같은 클래스의 `getMember()`가 쓰는 `EntityNotFoundException`과 헷갈리지 마세요. 이 예외가 나도 500 에러가 나는 게 아니라, 시큐리티가 받아서 **로그인 실패**로 처리해요. (시큐리티는 기본적으로 이 예외를 "비밀번호 틀림"과 같은 `BadCredentialsException`으로 바꿔서, 두 경우를 밖에서 구분할 수 없게 만들어요. 이유는 7단계-B에서 나와요.)
5. `List<GrantedAuthority> authorities`: 이 사람이 가진 **권한 목록**이에요. `GrantedAuthority`는 "부여된 권한 한 개"라는 뜻이고, 비유하면 출입증에 찍힌 **"일반 직원", "관리자" 같은 도장**이에요.
6. `if("admin".equals(username))`: 이 프로젝트의 규칙은 단순해요. 아이디가 정확히 `"admin"`이면 관리자, 나머지는 모두 일반 사용자예요. (권한을 DB에 저장하지 않고 코드로 정하는 간단한 방식이에요.)
7. `new SimpleGrantedAuthority(MemberRole.ADMIN.getValue())`: 권한 도장을 만들어요. `MemberRole.ADMIN.getValue()`의 값은 `"ROLE_ADMIN"`이에요. 왜 `ROLE_`이 붙는지는 3번 섹션에서 설명할게요.
8. `return new User(member.getUsername(), member.getPassword(), authorities);`: **아이디, DB에 저장된 BCrypt 암호문, 권한 목록**을 담아 `User`를 만들어 돌려줘요. 여기서 `User`는 우리 `Member` 엔티티가 아니라, **스프링 시큐리티가 제공하는 `org.springframework.security.core.userdetails.User` 클래스**예요. 이 클래스가 `UserDetails` 규격을 구현하고 있어서, 메서드의 반환 타입이 `UserDetails`인데도 `User`를 돌려줄 수 있어요.

- **들어오는 것**: 아이디 문자열 하나
- **다음으로 넘기는 것**: `UserDetails`(= 아이디 + 암호문 + 권한 목록)를 4단계의 담당자에게 돌려줘요.

### 6단계: 시큐리티가 비밀번호를 비교한다

- **들어오는 것**: 사용자가 입력한 **평문 비밀번호**(3단계에서 꺼낸 것)와, 5단계에서 받은 `UserDetails` 안의 **BCrypt 암호문**
- **누가**: 4단계의 담당자(`DaoAuthenticationProvider`)가, Day 2에서 `@Bean`으로 등록한 `PasswordEncoder`를 사용해서
- **하는 일**: `passwordEncoder.matches(입력한 평문, DB의 암호문)`을 호출해서 true/false를 받아요.
- **다음으로 넘기는 것**: 맞으면 "확인 완료된" 인증 결과를, 틀리면 실패를 돌려줘요.

여기서 꼭 기억할 점은 **비밀번호 비교 코드를 우리가 쓰지 않는다**는 거예요. 우리 `loadUserByUsername`에는 비밀번호와 관련된 `if`문이 전혀 없어요. 우리는 암호문을 카드에 담아서 넘기기만 하고, 비교는 시큐리티가 해요. 시험에 "비밀번호를 비교하는 주체는?"이 나오면 답은 "시큐리티가 `PasswordEncoder.matches`로 자동 비교"예요.

### 7단계-A: 성공하면 출입증을 보관하고 이동한다

- **들어오는 것**: "확인 완료" 인증 결과 (누구인지 + 권한 목록이 들어 있는 `Authentication` 객체)
- **누가**: 로그인 처리 필터
- **하는 일**:
  1. 이 인증 결과를 **SecurityContext에 넣어요.** 출입증을 목에 걸어 주는 거예요.
  2. 그리고 SecurityContext를 **세션(HttpSession)에 저장**해요.
  3. 브라우저에 "이 주소로 가세요"라고 리다이렉트를 보내요. Day 2의 `defaultSuccessUrl("/")` 설정에 따라 **원래 가려던 페이지가 있으면 그곳으로, 없으면 `/`로** 가요.
- **다음으로 넘기는 것**: 브라우저는 새 주소로 GET 요청을 보내요.

### 7단계-B: 실패하면 에러 화면으로 보낸다

아이디가 없든(5단계 예외) 비밀번호가 틀리든(6단계 false), 결과는 똑같이 **로그인 실패**예요. 시큐리티는 Day 2의 `failureUrl("/member/login/error")` 설정대로 브라우저를 그 주소로 보내요. 그러면 이번에는 우리 컨트롤러가 받아요.

```java
@GetMapping("/login/error")
public String loginError(Model model) {
    model.addAttribute("loginErrorMsg", "아이디 또는 비밀번호를 확인해주세요.");
    return "member/login";
}
```

1. `@GetMapping("/login/error")`: 클래스에 `@RequestMapping("/member")`가 붙어 있어서 실제 주소는 `/member/login/error`예요. `failureUrl`과 정확히 같은 주소예요.
2. `model.addAttribute("loginErrorMsg", ...)`: 화면에 보여 줄 에러 문구를 `loginErrorMsg`라는 이름표로 모델에 담아요.
3. `return "member/login"`: 로그인 화면을 **다시** 보여 줘요. `login.html`에 있는 `<p th:if="${loginErrorMsg}" th:text="${loginErrorMsg}">`가 이번에는 값이 있으니까 빨간 글씨로 문구가 나타나요.

"아이디가 없습니다" / "비밀번호가 틀렸습니다"를 구분하지 않고 "아이디 또는 비밀번호를 확인해주세요"라고만 보여 주는 데에도 이유가 있어요. 구분해서 알려 주면, 나쁜 사람이 **어떤 아이디가 존재하는지** 알아낼 수 있기 때문이에요.

### 8단계: 다음 요청부터는 세션이 "로그인 상태"를 기억한다

로그인에 성공한 다음, 사용자가 질문 목록을 누르면 새로운 요청이 가요. HTTP는 원래 **요청과 요청 사이를 기억하지 못해요.** 매번 처음 보는 손님처럼 대해요. 그럼 어떻게 로그인 상태가 유지될까요?

- <strong>세션(Session)</strong>은 서버가 사용자마다 따로 마련해 두는 **보관함**이에요. 브라우저는 그 보관함의 번호표를 쿠키(`JSESSIONID`)로 들고 있어요. 비유하면 **물품 보관소에 짐을 맡기고 받은 번호표**예요.
- 7단계-A에서 시큐리티가 SecurityContext를 바로 이 세션에 넣어 뒀어요.
- 다음 요청이 오면, 브라우저가 번호표(쿠키)를 함께 보내요. 시큐리티 필터가 그 번호로 세션을 찾아서 SecurityContext를 꺼내고, "아, 이 사람은 hong이고 ROLE_USER구나" 하고 **요청이 컨트롤러에 도착하기 전에** 다시 세팅해 둬요.
- 그래서 우리는 다시 로그인하지 않아도 되고, 컨트롤러에서 바로 "지금 누구인지"를 꺼내 쓸 수 있어요 (4번 섹션).

![그림 2. 세션: 로그인 상태를 기억하는 방법](img/02-session.svg)

그림에서 **번호표(JSESSIONID 쿠키)는 브라우저**에, **출입증(SecurityContext)은 서버의 보관함**에 있다는 점을 보세요. ①에서 번호표를 받고, ②부터는 요청할 때마다 번호표를 내밀어요.

로그인하지 않은 사용자의 요청에도 SecurityContext는 비어 있지 않아요. 시큐리티가 <strong>"익명 사용자(anonymous)"</strong>라는 임시 신분을 넣어 둬요. 그 이름이 `"anonymousUser"`예요. 7번 섹션(Auditing)에서 다시 나와요.

### 전체 흐름 한 줄 요약

> **폼 POST → CSRF 확인 → 로그인 필터가 아이디/비번 꺼냄 → AuthenticationManager → 우리 `loadUserByUsername`이 DB에서 회원을 찾아 `User`(UserDetails)로 반환 → 시큐리티가 `matches`로 비밀번호 비교 → 성공 시 SecurityContext에 넣고 세션에 저장 → `defaultSuccessUrl`로 이동 / 실패 시 `failureUrl`로 이동**

> **✋ 확인 질문**
> 친구가 "로그인할 때 비밀번호 비교는 `MemberService`에서 `if`문으로 하는 거지?"라고 물어요. 뭐라고 고쳐 줄까요? 그리고 `loadUserByUsername`은 무엇을 받아서 무엇을 돌려주나요?
>
> <details><summary>정답 보기</summary>
>
> `MemberService`는 비밀번호를 비교하지 않아요. `loadUserByUsername`은 **아이디(String) 하나만 받아서**, DB에서 회원을 찾고, **아이디 + BCrypt 암호문 + 권한 목록을 담은 `User`(UserDetails)를 돌려주기만** 해요. 비교는 그다음에 스프링 시큐리티가 `PasswordEncoder.matches(입력 평문, 암호문)`으로 자동으로 해요. 회원이 없으면 `UsernameNotFoundException`을 던져요.
> </details>

---

## 2. 권한(Role): 출입증에 찍힌 도장

### 왜 권한이 필요한가요?

로그인했다는 것은 "누구인지 확인됐다"는 뜻일 뿐이에요. 하지만 모든 로그인 사용자가 같은 일을 할 수 있으면 곤란해요. 예를 들어 "회원 강제 탈퇴" 같은 기능은 관리자만 써야 해요. 그래서 인증된 사람에게 <strong>역할(Role)</strong>이라는 도장을 찍어 두고, 기능마다 "이 도장이 있는 사람만"이라고 검사하는 거예요.

### MemberRole 코드 읽기

권한 이름을 문자열로 여기저기 직접 쓰면 오타가 나기 쉬워요. 그래서 enum으로 한곳에 모아 둔 게 이 코드예요.

```java
@Getter
public enum MemberRole {
    ADMIN("ROLE_ADMIN"),
    USER("ROLE_USER");

    private String value;

    MemberRole(String value) {
        this.value = value;
    }
}
```

1. `ADMIN("ROLE_ADMIN")`: `ADMIN`이라는 상수를 만들면서 생성자에 `"ROLE_ADMIN"`을 넘겨요. 그래서 `MemberRole.ADMIN.getValue()`는 `"ROLE_ADMIN"`이에요.
2. `USER("ROLE_USER")`: 마찬가지로 `MemberRole.USER.getValue()`는 `"ROLE_USER"`예요.
3. `private String value;` + `@Getter`: 각 상수가 가진 문자열 값과, 그걸 꺼내는 `getValue()`예요 (Lombok이 만들어 줘요).
4. `MemberRole(String value)`: enum의 생성자예요. 상수를 만들 때 괄호 안의 값을 저장해요.

### 왜 `ROLE_`을 붙이나요?

스프링 시큐리티는 권한을 그냥 **문자열**로 다뤄요. 그런데 그 문자열 중에서 **"역할(Role)"인 것은 `ROLE_`로 시작한다**는 약속이 있어요. 이 약속 때문에 권한을 검사하는 표현이 두 가지가 생겨요.

- `hasAuthority('ROLE_ADMIN')`: 권한 문자열을 **있는 그대로** 비교해요. 그래서 `ROLE_`까지 전부 써야 해요.
- `hasRole('ADMIN')`: 시큐리티가 앞에 **`ROLE_`을 자동으로 붙여서** `ROLE_ADMIN`을 찾아요. 그래서 `ROLE_` 없이 써요.

즉 `hasRole('ADMIN')`과 `hasAuthority('ROLE_ADMIN')`은 **같은 뜻**이에요. 반대로 `hasAuthority('ADMIN')`이라고 쓰면 `ADMIN`이라는 권한을 찾게 되는데, 우리가 부여한 것은 `ROLE_ADMIN`이니까 통과하지 못해요. 또 권한 문자열은 **대소문자를 구분**해요. `hasRole('admin')`은 `ROLE_admin`을 찾으니까 역시 통과하지 못해요 (아이디 `"admin"`과 권한 `ROLE_ADMIN`을 헷갈리지 마세요). 이 차이가 객관식에 자주 나와요.

> **✋ 확인 질문**
> 아이디가 `hong`인 사람과 `admin`인 사람이 로그인하면, 각각 어떤 권한 문자열을 갖게 되나요? 그리고 `hasRole('ADMIN')`과 같은 뜻의 표현은 무엇인가요?
>
> <details><summary>정답 보기</summary>
>
> `hong` → `"ROLE_USER"`, `admin` → `"ROLE_ADMIN"`이에요 (`loadUserByUsername`의 `if("admin".equals(username))` 때문). `hasRole('ADMIN')`은 `ROLE_`을 자동으로 붙이므로 `hasAuthority('ROLE_ADMIN')`과 같아요.
> </details>

---

## 3. 두 겹의 문: URL 보안과 메서드 보안

### 왜 두 겹이 필요한가요?

Day 2에서 `SecurityConfig`의 `authorizeHttpRequests`로 **주소(URL) 단위**의 문을 만들었어요. 그런데 이 프로젝트는 `/question/**` 전체를 `permitAll()`로 열어 뒀어요. 질문 목록과 상세는 로그인하지 않은 사람도 볼 수 있어야 하니까요.

문제는 같은 `/question/` 아래에 있는 `/question/create`(질문 등록)예요. 이건 로그인한 사람만 해야 해요. URL 규칙으로 하나하나 예외를 만들 수도 있지만, 교수님은 **메서드 하나하나에 직접 자물쇠를 거는 방법**을 썼어요. 이게 **메서드 보안**이에요.

비유하면 이래요. URL 보안은 **건물 층 입구의 문**이고, 메서드 보안은 **그 층 안 특정 사무실 문에 따로 단 자물쇠**예요. 층에는 누구나 들어갈 수 있어도, 그 사무실에는 출입증이 있어야 들어갈 수 있어요.

### 메서드 보안을 켜는 스위치

`@PreAuthorize`는 **그냥 붙인다고 동작하지 않아요.** 먼저 스위치를 켜야 해요. 그 스위치가 `SecurityConfig` 위에 있는 이 한 줄이에요.

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity(prePostEnabled = true)  // @PreAuthorize 애노테이션을 메서드 단위로 사용하기 위해 필요
public class SecurityConfig {
```

1. `@EnableWebSecurity`: URL 단위 보안(필터 체인)을 켜는 스위치예요. Day 2 내용이에요.
2. `@EnableMethodSecurity(prePostEnabled = true)`: **메서드 단위 보안을 켜는 스위치**예요. `prePostEnabled = true`는 `@PreAuthorize`(메서드 실행 **전**에 검사)를 쓰겠다는 뜻이에요. 사실 `@EnableMethodSecurity`에서는 이 값의 기본값이 이미 `true`라서, `@EnableMethodSecurity`만 써도 똑같이 동작해요. 교수님은 뜻을 분명히 하려고 적어 둔 거예요.

이 줄이 없으면 어떻게 될까요? 컴파일 에러도 안 나고, 실행도 잘 돼요. 그런데 `@PreAuthorize`가 **아무 효과 없이 무시돼요.** 그래서 비로그인 사용자도 질문 등록이 가능해지는, 눈에 잘 안 띄는 보안 구멍이 생겨요. 시험에 "`@PreAuthorize`가 동작하려면 필요한 설정은?"이 나오면 답은 이거예요.

### `@PreAuthorize` 붙이는 곳

```java
@PreAuthorize("isAuthenticated()") // 로그인한 사용자만 접근 가능
@GetMapping("/create")
public String createInputForm(QuestionDto questionDto) {
    return "question/inputForm";
}
```

1. `@PreAuthorize("isAuthenticated()")`: 이 메서드가 **실행되기 직전에** 스프링이 괄호 안의 조건을 검사해요. 조건이 거짓이면 메서드 본문은 아예 실행되지 않아요.
2. `isAuthenticated()`: "로그인한(인증된) 사용자인가?"라는 조건이에요. 함께 자주 나오는 조건으로는 `isAnonymous()`(로그인 안 한 사용자인가), `hasRole('ADMIN')`(관리자인가), `permitAll`(항상 허용)이 있어요.
3. `@GetMapping("/create")`: 클래스의 `@RequestMapping("/question")`과 합쳐져서 `/question/create`예요.

### 비로그인 사용자가 `/question/create`에 가면 어떻게 될까요?

순서대로 따라가 볼게요.

1. **URL 보안(필터)**: `/question/**`는 `permitAll()`이니까 **통과**해요.
2. **메서드 보안**: `createInputForm` 실행 직전에 `isAuthenticated()`를 검사해요. 이 사용자는 익명 사용자니까 **거짓**이에요. 그래서 "접근 거부" 예외(`AccessDeniedException` 계열)가 발생해요.
3. 이 예외를 시큐리티 필터(`ExceptionTranslationFilter`)가 받아서 살펴봐요. "거부된 사람이 **아직 로그인도 안 한 익명 사용자**네? 그럼 로그인부터 하라고 해야지" 하고 **로그인 페이지로 리다이렉트**해요. 이때 원래 가려던 주소(`/question/create`)를 기억해 둬요.
4. 사용자가 로그인에 성공하면, 1번 섹션 7단계-A에서 말한 대로 **원래 가려던 `/question/create`로 돌아가요.**

![그림 3. 두 겹의 문: URL 보안과 메서드 보안](img/03-two-doors.svg)

그림의 세 줄을 비교해 보세요. 문 1(URL 보안)은 세 경우 모두 통과예요. 결과를 가르는 것은 <strong>문 2(메서드 보안)</strong>예요. C줄처럼 스위치(`@EnableMethodSecurity`)가 꺼지면 문 2가 회색으로 사라져서, 비로그인 사용자도 그냥 들어가요.

반면, 이미 로그인한 사람이 권한이 부족한 경우(예: `ROLE_USER`인 hong이 `hasRole('ADMIN')` 메서드를 호출)에는 같은 접근 거부 예외라도 로그인 페이지가 아니라 **403 Forbidden**이 나요. 이미 누구인지는 아는데 허락이 안 되는 거니까요. 시험에 자주 나오는 대비예요.

- 비로그인 사용자가 막힘 → **로그인 페이지로 리다이렉트** (인증이 먼저 필요)
- 로그인한 사용자가 권한 부족으로 막힘 → **403 Forbidden** (인가 실패)

> **✋ 확인 질문**
> 누군가 실수로 `SecurityConfig`에서 `@EnableMethodSecurity(prePostEnabled = true)` 줄을 지웠어요. 비로그인 사용자가 `/question/create`에 접속하면 어떻게 될까요? 지우기 전에는 어떻게 됐나요?
>
> <details><summary>정답 보기</summary>
>
> 지운 뒤에는 `@PreAuthorize`가 무시되고, URL 규칙(`/question/**` permitAll)만 남아요. 그래서 **질문 등록 폼이 그냥 열려요** (보안 구멍). 지우기 전에는 URL 단계는 통과해도 메서드 보안에서 막혀서 **로그인 페이지로 이동**했어요.
> </details>

---

## 4. "지금 로그인한 사람이 누구야?": Principal

### 왜 필요한가요?

질문을 저장할 때는 **작성자**도 같이 저장해야 해요. 그런데 질문 작성 폼에는 제목과 내용만 있고 작성자 입력칸은 없어요. 만약 폼에 "작성자 id"를 hidden으로 넣어서 받으면 어떻게 될까요? 브라우저 개발자 도구로 그 값을 바꿔서 **남의 이름으로 글을 쓸 수 있어요.** 그래서 작성자는 사용자가 보낸 값이 아니라, <strong>서버가 이미 확인해 둔 로그인 정보(SecurityContext)</strong>에서 꺼내야 해요.

### Principal이란?

`Principal`은 "이 요청의 **주체**(당사자)"를 뜻하는 자바 표준 인터페이스예요. 컨트롤러 메서드 파라미터에 `Principal principal`이라고 적어 두면, 스프링이 SecurityContext에서 로그인 정보를 꺼내서 **자동으로 넣어 줘요.** 비유하면 **출입증을 스캔하면 나오는 이름**이에요. `principal.getName()`을 부르면 **로그인한 사람의 username 문자열**이 나와요.

실제로 이 파라미터에 들어오는 객체는 SecurityContext 안에 들어 있는 인증 정보(`Authentication`)예요. `Authentication`이 `Principal`을 상속하고 있어서 그대로 넣을 수 있어요. 그리고 <strong>로그인하지 않은 사용자의 요청이면 <code>principal</code>은 <code>null</code></strong>이에요. 그래서 `principal.getName()`을 쓰는 메서드에는 꼭 `@PreAuthorize("isAuthenticated()")`가 함께 붙어 있어요.

### 질문 등록 코드 따라가기

이 코드는 로그인한 사람을 작성자로 해서 질문을 저장하는 메서드예요.

```java
@PreAuthorize("isAuthenticated()") // 로그인한 사용자만 접근 가능 --> 스프링 시큐리티 설정 필요
@PostMapping("/create")
public String createQeustion(@Valid QuestionDto questionDto,
                             BindingResult bindingResult,
                             Principal principal){ // 현재 로그인한 사용자 정보

    if(bindingResult.hasErrors()){
        return "question/inputForm";
    }

    Member author = memberService.getMember(principal.getName()); // 현재 로그인한 사용자의 Member 엔티티 조회

    questionService.createQuestion(questionDto, author);

    return "redirect:/question/list";
}
```

1. `@PreAuthorize("isAuthenticated()")`: 로그인한 사람만 이 메서드를 실행할 수 있어요. 그래서 아래에서 `principal`이 null일 걱정이 없어요. (이 줄이 없으면 비로그인 사용자의 요청에서 `principal.getName()`이 `NullPointerException`을 일으켜요.)
2. `@Valid QuestionDto questionDto, BindingResult bindingResult`: 제목과 내용을 받고 검증해요. Day 2에서 배운 그대로예요.
3. `Principal principal`: 스프링이 SecurityContext에서 꺼내 **자동으로 채워 주는** 파라미터예요. 우리가 만드는 게 아니에요.
4. `principal.getName()`: 로그인한 사람의 **username 문자열**(예: `"hong"`)이에요. `Member` 객체가 아니에요.
5. `memberService.getMember(principal.getName())`: 그래서 이 username으로 DB에서 `Member` 엔티티를 **다시 조회**해요. 없으면 `EntityNotFoundException`을 던져요.
6. `questionService.createQuestion(questionDto, author)`: 서비스에서 `Question.builder()...author(author)...build()`로 작성자를 연결하고 `save`해요. 이때 DB의 question 테이블에는 `member_id` 컬럼(외래키)에 그 회원의 id가 저장돼요.
7. `return "redirect:/question/list"`: 저장 후 목록으로 이동해요.

데이터가 이동하는 길을 한 줄로 정리하면 이래요.
**세션 → SecurityContext → `Principal` → `getName()`(username 문자열) → `memberService.getMember()`로 `Member` 조회 → `Question.author`에 연결 → `save` 시 `member_id`로 저장**

![그림 4. 로그인한 사람이 질문의 작성자가 되기까지](img/04-principal.svg)

그림은 윗줄에서 오른쪽으로, 아랫줄에서 왼쪽으로 읽어요. ④에서 나온 것이 <strong>글자 "hong"</strong>이라는 점, 그래서 ⑤에서 DB를 한 번 더 조회해 **Member 객체**로 바꾼다는 점을 보세요.

### 작성자만 수정·삭제할 수 있게: 서버에서 다시 검사

로그인만 했다고 **남의 글**까지 수정하면 안 되겠죠. 그래서 수정·삭제 메서드는 `@PreAuthorize`로 로그인을 확인한 다음, **글의 작성자와 지금 로그인한 사람이 같은지**를 한 번 더 비교해요.

```java
@PreAuthorize("isAuthenticated()") // 로그인한 사용자만 접근 가능
@GetMapping("/delete/{id}")
public String deleteQuestion(@PathVariable("id") Long id, Principal principal) {

    Question question = questionService.getQuestion(id);

    if(!question.getAuthor().getUsername().equals(principal.getName())) {
        throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "삭제 권한이 없습니다.");
    }

    questionService.delete(question);

    return "redirect:/";
}
```

1. `questionService.getQuestion(id)`: 삭제하려는 질문을 DB에서 가져와요.
2. `question.getAuthor().getUsername()`: 그 질문을 **쓴 사람**의 username이에요.
3. `principal.getName()`: **지금 요청한 사람**의 username이에요.
4. `!...equals(...)`: 둘이 다르면, 즉 남의 글이면 →
5. `throw new ResponseStatusException(HttpStatus.BAD_REQUEST, ...)`: 예외를 던져서 에러 응답을 보내요. 삭제 코드까지 가지 못해요.

작은 관찰 하나만 덧붙일게요. 교수님 코드에서 질문 수정·삭제와 답변 삭제는 `BAD_REQUEST`(400)을, 답변 수정은 `FORBIDDEN`(403)을 써요. 섞여 있는 거예요. 의미상으로는 "누구인지는 알지만 허락할 수 없음"이니까 **403 FORBIDDEN이 더 맞는 표현**이에요.

> **✋ 확인 질문**
> `principal.getName()`의 값은 무엇이고, 왜 바로 `Question.author`에 넣지 못하고 `memberService.getMember()`를 한 번 더 호출하나요?
>
> <details><summary>정답 보기</summary>
>
> `principal.getName()`은 로그인한 사람의 **username 문자열**이에요. `Question.author`의 타입은 `Member` 엔티티라서, 문자열을 그대로 넣을 수 없어요. 그래서 username으로 DB에서 `Member`를 조회한 뒤 연결해요.
> </details>

---

## 5. 화면에서의 시큐리티: `sec:` 속성

### 무엇을 하는 건가요?

같은 헤더라도 로그인 전에는 "회원 가입 / 로그인"이, 로그인 후에는 "로그아웃"이 보여야 해요. 또 질문 상세 화면의 수정·삭제 버튼은 작성자 본인에게만 보여야 자연스러워요. 이렇게 **화면에서 로그인 상태에 따라 보이고 안 보이게** 하는 기능이 Thymeleaf의 `sec:` 속성이에요. `build.gradle`에 들어 있는 `thymeleaf-extras-springsecurity6` 라이브러리가 이 기능을 제공해요.

### 헤더 메뉴 코드

```html
<html xmlns:th="http://www.thymeleaf.org"
      xmlns:sec="http://www.thymeleaf.org/extras/spring-security">

<li class="nav-item" sec:authorize="isAnonymous()">
    <a class="nav-link text-white" href="/member/signup">회원 가입</a>
</li>
<li class="nav-item" sec:authorize="isAnonymous()">
    <a class="nav-link text-white" href="/member/login">로그인</a>
</li>
<li class="nav-item" sec:authorize="isAuthenticated()">
    <a class="nav-link text-white" href="/member/logout">로그아웃</a>
</li>
```

1. `xmlns:sec="..."`: `sec:`로 시작하는 속성을 쓰겠다는 선언이에요. `th:`를 쓰려고 `xmlns:th`를 선언하는 것과 같아요.
2. `sec:authorize="isAnonymous()"`: **로그인하지 않은 사용자에게만** 이 `<li>`를 그려요. 그래서 회원 가입과 로그인 메뉴는 비로그인 상태에서만 보여요.
3. `sec:authorize="isAuthenticated()"`: **로그인한 사용자에게만** 그려요. 그래서 로그아웃 메뉴는 로그인 후에만 보여요.

조건이 거짓이면 그 태그는 **HTML에서 아예 빠져요.** CSS로 숨기는 게 아니라, 브라우저에 도착하는 HTML에 없어요.

### 상세 화면의 수정 버튼 코드

```html
<a th:href="@{|/question/modify/${question.id}|}"
   class="btn btn-sm btn-outline-primary"
   sec:authorize="isAuthenticated()"
   th:if="${question.author != null and
  #authentication.getPrincipal().getUsername() == question.author.username}"
   th:text="수정">수정
</a>
```

1. `sec:authorize="isAuthenticated()"`: 먼저 로그인한 사람에게만 그려요.
2. `#authentication`: 템플릿에서 쓸 수 있는 **현재 인증 정보** 객체예요. SecurityContext에 들어 있는 바로 그것이에요.
3. `#authentication.getPrincipal()`: 1번 섹션 5단계에서 `loadUserByUsername`이 돌려준 **그 `User`(UserDetails) 객체**예요. 이름이 비슷해서 헷갈리는데, 4번 섹션의 `Principal` 파라미터는 인증 정보 **전체**(`Authentication`)이고, `getPrincipal()`은 그 안에 담긴 `User`예요. 둘 다 결국 username을 꺼낼 수 있어요 (`getName()` / `getUsername()`).
4. `.getUsername()`: 그 사람의 username이에요.
5. `== question.author.username`: 글쓴이와 같을 때만 버튼을 그려요.
6. `question.author != null and ...`: 예전에 작성자 없이 저장된 글이 있으면 `question.author`가 null이라서, `.username`을 꺼내다가 에러가 나요. 그걸 막는 안전장치예요.

### ⚠️ 그런데 왜 컨트롤러에서 또 검사하나요?

화면에서 버튼을 숨기는 것은 **편의 기능일 뿐, 보안이 아니에요.** 버튼이 안 보여도, 사용자는 주소창에 `localhost:8080/question/delete/3`을 **직접 입력**할 수 있어요. 버튼은 요청을 편하게 보내 주는 수단일 뿐이고, 요청 자체는 언제든 직접 만들 수 있거든요.

그래서 진짜 보안은 **서버에서 한 번 더 검사**하는 거예요. 4번 섹션의 `if(!question.getAuthor().getUsername().equals(principal.getName()))`가 바로 그 역할이에요. 정리하면 이래요.

- **화면(`sec:authorize`, `th:if`)**: 사용자에게 헷갈리지 않는 화면을 보여 주기 위해
- **서버(`@PreAuthorize`, 작성자 비교)**: 실제로 막기 위해

![그림 5. 버튼 숨기기는 편의 기능, 서버 검사가 진짜 보안](img/05-hide-vs-check.svg)

그림의 윗줄은 버튼이 안 보이게 되는 과정이고, 아랫줄은 주소창에 직접 입력했을 때의 과정이에요. 아랫줄에서 실제로 삭제를 막는 것은 **주황색 ★ 작성자 비교** 상자예요. 이 검사가 없으면 빨간 점선 상자처럼 남의 글이 삭제돼요.

> **✋ 확인 질문**
> 상세 화면에서 수정 버튼을 작성자에게만 보이게 했어요. 그래도 컨트롤러에서 작성자 검사를 지우면 안 되는 이유는 무엇인가요?
>
> <details><summary>정답 보기</summary>
>
> 버튼이 안 보여도 주소창에 `/question/modify/3`이나 `/question/delete/3`을 직접 입력해서 요청할 수 있기 때문이에요. 화면에서 숨기는 것은 보안이 아니고, **서버 검사가 진짜 보안**이에요.
> </details>

---

## 6. 로그아웃: 출입증 반납

### 무엇을 하는 건가요?

로그아웃은 로그인의 반대예요. 세션에 맡겨 둔 출입증(SecurityContext)을 **치우고**, 보관함(세션) 자체를 **무효화**하는 거예요. 그러면 다음 요청부터는 다시 익명 사용자가 돼요.

이 프로젝트의 헤더에 있는 로그아웃 링크는 `href="/member/logout"`이에요. 링크를 누르는 건 **GET 요청**이에요. 그래서 교수님은 그 GET 요청을 받는 메서드를 `MemberController`에 직접 만들었어요.

```java
@GetMapping("/logout")
public String logout(HttpServletRequest request, HttpServletResponse response) {
    log.info("============ LOGOUT ============");
    Authentication authentication = SecurityContextHolder.getContext().getAuthentication();
    if(authentication != null) {
        new SecurityContextLogoutHandler().logout(request, response, authentication);
    }
    return "redirect:/";
}
```

1. `@GetMapping("/logout")`: 클래스의 `/member`와 합쳐서 <strong>GET `/member/logout`</strong>이에요. `/member/**`는 `permitAll()`이라서 필터에서 막히지 않아요.
2. `SecurityContextHolder.getContext().getAuthentication()`: **코드 어디에서든 현재 인증 정보를 꺼내는 방법**이에요. `SecurityContextHolder`는 지금 요청의 SecurityContext를 들고 있는 보관 장소이고, `.getContext()`로 SecurityContext를, `.getAuthentication()`으로 그 안의 인증 정보를 꺼내요. 컨트롤러 파라미터로 `Principal`을 받을 수 없는 곳(예: 7번 섹션의 Auditing 클래스)에서도 이 방법으로 꺼낼 수 있어요.
3. `if(authentication != null)`: 인증 정보가 있을 때만 로그아웃 처리를 해요.
4. `new SecurityContextLogoutHandler().logout(request, response, authentication)`: 시큐리티가 제공하는 로그아웃 도우미예요. **세션을 무효화**하고 **SecurityContext를 비워요.** 출입증 반납이에요.
5. `return "redirect:/"`: 메인 페이지로 보내요.

`SecurityConfig`에는 `http.logout(Customizer.withDefaults());`도 있어요. 이건 시큐리티의 기본 로그아웃 기능인데, 기본 주소가 <strong>POST `/logout`</strong>이에요. 링크(GET)로는 그 기능을 쓸 수 없어서, 이 프로젝트는 GET `/member/logout`을 직접 만들어 쓰는 거예요.

> **✋ 확인 질문**
> 컨트롤러 파라미터에 `Principal`이 없는 곳에서 현재 로그인 정보를 꺼내려면 어떻게 쓰나요?
>
> <details><summary>정답 보기</summary>
>
> `SecurityContextHolder.getContext().getAuthentication()`이에요. `MemberController.logout()`과 `AuditorAwareImpl`이 이 방법을 써요.
> </details>

---

## 7. Auditing: 작성일과 작성자를 자동으로 기록하기

### 왜 필요한가요?

질문, 답변, 회원 모두 "언제 만들어졌나", "언제 수정됐나"를 기록해야 해요. 질문과 답변은 "누가 만들었나"도 기록해야 해요. 이걸 서비스 메서드마다 `setCreated(LocalDateTime.now())`처럼 직접 넣으면 **빠뜨리기 쉽고, 같은 코드가 반복**돼요. 그래서 JPA가 **저장하거나 수정하는 순간 자동으로 채워 주게** 만드는 기능이 Auditing(감사 기록)이에요. 비유하면 **문서에 자동으로 찍히는 "작성일시·작성자" 결재 도장**이에요.

이게 오늘 시큐리티 수업에 들어 있는 이유는, "누가 만들었나"를 **SecurityContext에서 꺼내기** 때문이에요.

### ① 스위치 켜기: AuditConfig

```java
@Configuration
@EnableJpaAuditing
public class AuditConfig {

    @Bean
    public AuditorAware<String> auditorAware() {
        return new AuditorAwareImpl();
    }
}
```

1. `@EnableJpaAuditing`: JPA Auditing 기능을 켜는 **스위치**예요. 이게 없으면 아래의 `@CreatedDate` 같은 어노테이션이 아무것도 하지 않아요. (`@EnableMethodSecurity`가 없으면 `@PreAuthorize`가 무시되는 것과 똑같은 패턴이에요.)
2. `@Bean AuditorAware<String>`: "작성자를 누구로 기록할지" 알려 주는 객체를 빈으로 등록해요. 아래 ③에서 자세히 볼게요.

### ② 공통 부모 클래스: BaseTimeEntity, BaseEntity

여러 엔티티에 똑같이 들어가는 필드(작성일, 수정일, 작성자)를 부모 클래스 하나에 모아 둔 거예요.

```java
@EntityListeners(AuditingEntityListener.class)
@MappedSuperclass
@Getter
@Setter
public class BaseTimeEntity {
    @CreatedDate
    @Column(updatable = false)
    private LocalDateTime created;

    @LastModifiedDate
    private LocalDateTime updated;
}

@EntityListeners(AuditingEntityListener.class)
@MappedSuperclass
@Getter
@Setter
public class BaseEntity extends BaseTimeEntity{
    @CreatedBy
    @Column(updatable = false)
    private String createdBy;

    @LastModifiedBy
    private String modifiedBy;
}
```

1. `@MappedSuperclass`: "나는 **테이블을 만들지 않는** 부모 클래스예요. 대신 내 필드를 자식 엔티티의 **컬럼으로 물려줄게요**"라는 뜻이에요. 그래서 `base_time_entity` 같은 테이블은 생기지 않고, `question` 테이블 안에 `created`, `updated`, `created_by`, `modified_by` 컬럼이 생겨요.
2. `@EntityListeners(AuditingEntityListener.class)`: 저장·수정 순간을 지켜보다가 값을 채워 주는 **감시자**를 붙여요.
3. `@CreatedDate` + `@Column(updatable = false)`: 처음 저장할 때의 시간을 넣고, 이후 수정할 때는 **바뀌지 않게** 막아요.
4. `@LastModifiedDate`: 수정할 때마다 시간을 새로 넣어요. 처음 저장할 때도 비워 두지 않고 `created`와 같은 시간을 넣어요 (`@LastModifiedBy`도 마찬가지).
5. `@CreatedBy` / `@LastModifiedBy`: 만든 사람과 마지막으로 수정한 사람을 넣어요. 이 값은 ③의 `AuditorAware`에게 물어봐서 채워요.
6. `BaseEntity extends BaseTimeEntity`: 시간 + 작성자 = `BaseEntity`, 시간만 = `BaseTimeEntity`예요.

누가 무엇을 상속하는지도 시험에 나올 수 있어요.
- `Question`, `Answer` → `BaseEntity`를 상속해요 (시간 + 작성자).
- `Member` → `BaseTimeEntity`만 상속해요 (시간만). 회원가입은 **로그인하기 전에** 하는 일이라서, 그 순간에는 기록할 "작성자"가 없기 때문이에요.

### ③ 작성자는 어디서 오나: AuditorAwareImpl

```java
public class AuditorAwareImpl implements AuditorAware<String> {
    @Override
    public Optional<String> getCurrentAuditor() {
        Authentication authentication = SecurityContextHolder.getContext().getAuthentication();

        String userId = "";
        if(authentication != null) {
            userId = authentication.getName();
        }
        return Optional.of(userId);
    }
}
```

1. `implements AuditorAware<String>`: "현재 작성자를 String으로 알려 주는 담당자"라는 규격이에요.
2. `getCurrentAuditor()`: 엔티티를 저장하거나 수정할 때마다 JPA가 이 메서드를 호출해요.
3. `SecurityContextHolder.getContext().getAuthentication()`: 6번 섹션에서 배운 그 방법으로 **현재 로그인 정보**를 꺼내요.
4. `authentication.getName()`: 로그인한 사람의 **username**이에요. 이 값이 `createdBy`와 `modifiedBy`에 들어가요.
5. `return Optional.of(userId)`: 작성자를 Optional에 담아 돌려줘요.

그러니까 `createdBy` 값은 사용자가 폼으로 보낸 값이 **아니라**, 서버의 SecurityContext에서 나온 값이에요. 4번 섹션에서 "작성자는 서버가 확인한 정보에서 꺼내야 한다"고 했던 것과 같은 원리예요. 참고로 로그인하지 않은 상태에서 저장하면, 1번 섹션 8단계에서 말한 익명 사용자의 이름인 `"anonymousUser"`가 들어가요.

![그림 6. Auditing: 상속 구조와 createdBy 값의 출처](img/06-auditing.svg)

그림의 왼쪽은 **누가 무엇을 물려받는지**예요. Member는 시간만, Question과 Answer는 시간 + 작성자를 물려받아요. 오른쪽은 `save` 한 번에 `createdBy`가 채워지기까지의 순서예요. ④에서 SecurityContext가 등장하는 게 이 내용이 시큐리티 수업에 들어 있는 이유예요.

> **✋ 확인 질문**
> `question` 테이블에 `created_by` 컬럼이 생기는 이유와, 그 컬럼에 들어가는 값이 어디서 오는지 설명해 보세요.
>
> <details><summary>정답 보기</summary>
>
> `Question`이 `BaseEntity`를 상속하고, `BaseEntity`는 `@MappedSuperclass`라서 테이블 없이 필드만 자식에게 컬럼으로 물려줘요. 그래서 `question` 테이블에 `created_by`가 생겨요. 값은 `@CreatedBy`가 `AuditorAware` 구현체(`AuditorAwareImpl`)에게 물어봐서 채우고, `AuditorAwareImpl`은 `SecurityContextHolder`에서 꺼낸 **로그인한 사람의 username**을 돌려줘요. `@EnableJpaAuditing`이 켜져 있어야 동작해요.
> </details>

---

## 8. 시험 직전 요약

> **한 줄 핵심:** 인증 = 누구인지 확인(로그인), 인가 = 무엇을 할 수 있는지 허락(권한).

#### ① 로그인 흐름: 순서를 묻는 문제 대비

```text
폼 POST /member/login          (이걸 받는 컨트롤러 메서드는 없음)
 → CSRF 확인
 → 로그인 필터 (UsernamePasswordAuthenticationFilter)
 → AuthenticationManager
 → ★ 우리 코드: loadUserByUsername(username)   아이디만 받아 DB 조회
 → 시큐리티가 passwordEncoder.matches로 비밀번호 비교
 → 성공: SecurityContext에 넣고 세션에 저장 (브라우저는 JSESSIONID 쿠키)
   실패: failureUrl("/member/login/error") → loginError()가 loginErrorMsg를 담아 로그인 화면
```

#### ② loadUserByUsername

| 무엇 | 답 |
|---|---|
| 구현하는 인터페이스 | UserDetailsService |
| 받는 값 | username **하나** (비밀번호 비교는 안 함) |
| 반환 타입 | UserDetails |
| 실제로 반환하는 것 | new User(username, BCrypt 암호문, 권한 목록). 시큐리티의 User이고 우리 Member가 아님 |
| 회원이 없으면 | UsernameNotFoundException → 500이 아니라 **로그인 실패** 처리 |

#### ③ 권한 (ROLE)

| 무엇 | 답 |
|---|---|
| "admin"으로 가입 | ROLE_ADMIN, 나머지는 ROLE_USER |
| hasRole('ADMIN') | = hasAuthority('ROLE_ADMIN') (ROLE_을 알아서 붙여 줌) |
| hasAuthority('ADMIN') | ❌ 통과 못 함 (ROLE_을 안 붙여 줌) |
| hasRole('admin') | ❌ 통과 못 함 (대소문자 구분) |
| @PreAuthorize가 동작하려면 | @EnableMethodSecurity 필요. 없으면 **조용히 무시** (prePostEnabled 기본값 true) |

#### ④ 막히면 어디로 가나?

| 상황 | 결과 |
|---|---|
| 비로그인 + @PreAuthorize("isAuthenticated()") | **로그인 페이지로 이동** → 로그인하면 원래 페이지로 |
| 로그인했지만 권한 부족 | **403 Forbidden** |
| 비로그인 요청의 Principal | **null** (그래서 @PreAuthorize와 함께 씀) |
| 작성자가 아닌데 수정·삭제 (교수님 코드) | 질문 수정·삭제와 답변 삭제는 400, 답변 수정은 403 |

#### ⑤ 작성자 정보 꺼내기

```text
Principal principal
 → principal.getName()            "hong" (username 문자열)
 → memberService.getMember("hong") Member 엔티티
 → question.author 에 연결
```

| 어디서 | 어떻게 |
|---|---|
| 아무 곳에서나 | SecurityContextHolder.getContext().getAuthentication() |
| 화면: 비로그인만 보이기 | sec:authorize="isAnonymous()" |
| 화면: 로그인만 보이기 | sec:authorize="isAuthenticated()" |
| 화면: 로그인한 아이디 | #authentication.getPrincipal().getUsername() |

화면에서 버튼을 숨기는 건 **보안이 아니에요.** 주소를 직접 입력할 수 있으니 서버에서 작성자를 다시 검사해요.

#### ⑥ 로그아웃

| 방식 | 내용 |
|---|---|
| 교수님 코드 | GET /member/logout → SecurityContextLogoutHandler().logout(...) → 세션 무효화 + 컨텍스트 비우기 |
| 시큐리티 기본 | POST /logout |

#### ⑦ Auditing

| 어노테이션 | 역할 |
|---|---|
| @EnableJpaAuditing | 기능 켜기 |
| @MappedSuperclass | 테이블 없이 **필드만** 물려줌 |
| @EntityListeners(AuditingEntityListener.class) | 저장 순간을 감시 |
| @CreatedDate / @LastModifiedDate | 시간 자동 기록 |
| @CreatedBy / @LastModifiedBy | 작성자 = AuditorAware가 SecurityContext에서 꺼낸 **username** |

상속 구조: Question·Answer → BaseEntity(시간 + 작성자) → BaseTimeEntity(시간), Member → BaseTimeEntity(시간만)

#### ⑧ 자주 나오는 함정

| ❌ 틀린 생각 | ✅ 맞는 답 |
|---|---|
| loadUserByUsername이 비밀번호를 비교 | 아이디로 조회만. 비교는 시큐리티가 |
| 회원이 없으면 500 에러 | 로그인 실패 → 에러 메시지와 로그인 화면 |
| 권한이 부족하면 로그인 페이지로 | **403** (로그인 페이지는 비로그인일 때) |
| 버튼을 숨기면 안전 | 서버 검사가 진짜 보안 |
| @EnableMethodSecurity가 없으면 에러 | 에러 없이 @PreAuthorize가 무시됨 |

📖 공식 문서 (폼 로그인 동작 원리): https://docs.spring.io/spring-security/reference/servlet/authentication/passwords/form.html

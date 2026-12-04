# Day 3 — 스프링 시큐리티 ②: 로그인 흐름, 권한, 로그인 사용자 정보

교재: `member/service/MemberService.java`, `member/constant/MemberRole.java`, `member/controller/MemberController.java`, `question/controller/QuestionController.java`, `answer/controller/AnswerController.java`, `templates/fragments/header.html`, `templates/question/detail.html`, `audit/*`

---

## 1. 로그인 버튼을 누르면 일어나는 일 (★ 가장 중요)

```
[login.html]  POST /member/login   (username, password, _csrf)
    ▼
① CSRF 필터: 토큰 확인 (없으면 403)
    ▼
② 로그인 처리 필터(UsernamePasswordAuthenticationFilter)
   폼에서 username/password를 꺼내 "인증 전 토큰"을 만듦
    ▼
③ AuthenticationManager → (DaoAuthenticationProvider)
    ▼
④ ★ MemberService.loadUserByUsername(username)     ← 우리가 작성한 코드는 여기 하나
     memberRepository.findByUsername(username)
       없으면 → UsernameNotFoundException
       있으면 → 권한 목록 만들기 ("admin"이면 ROLE_ADMIN, 아니면 ROLE_USER)
     return new User(member.getUsername(), member.getPassword(/*BCrypt 해시*/), authorities);
    ▼
⑤ passwordEncoder.matches(입력한 평문, DB의 해시)   ← 시큐리티가 자동으로 비교
    ▼
⑥-성공: 인증된 Authentication을 SecurityContext에 저장 → 세션에 보관
        → defaultSuccessUrl("/") (원래 가려던 페이지가 있으면 그곳)
⑥-실패: failureUrl("/member/login/error") → MemberController.loginError
        → model에 loginErrorMsg → login.html에 "아이디 또는 비밀번호를 확인해주세요."
```

- **비밀번호 비교 코드를 우리가 직접 쓰지 않습니다.** 우리는 "username으로 회원을 찾아 `UserDetails`로 돌려주는 것"만 담당합니다.
- `MemberService implements UserDetailsService`이고 `@Service`로 빈 등록되어 있으므로, 시큐리티가 **자동으로** 이 클래스를 사용합니다.
- 반환하는 `User`는 우리 엔티티가 아니라 시큐리티의 `org.springframework.security.core.userdetails.User`입니다. `UserDetails`를 구현한 클래스입니다.
- 로그인한 뒤의 요청은 **세션**에서 SecurityContext를 꺼내 "이 사람은 로그인한 상태"로 처리합니다.

---

## 2. 권한(Role)

```java
public enum MemberRole {
    ADMIN("ROLE_ADMIN"),
    USER("ROLE_USER");
    private String value;
}
// loadUserByUsername 안에서
authorities.add(new SimpleGrantedAuthority(MemberRole.ADMIN.getValue()));   // "ROLE_ADMIN"
```
- 권한 문자열 앞에 **`ROLE_` 접두사**를 붙이는 것이 규칙입니다.
- `hasRole('ADMIN')`은 내부적으로 `ROLE_`을 붙여 `ROLE_ADMIN`을 검사합니다. `hasAuthority('ROLE_ADMIN')`과 같은 뜻입니다.
- 이 프로젝트에서는 아이디가 `"admin"`이면 ADMIN, 나머지는 USER입니다.

---

## 3. 두 겹의 문: URL 보안과 메서드 보안

| | URL 단위 (Day 2) | 메서드 단위 |
|---|---|---|
| 어디에 | `SecurityConfig`의 `authorizeHttpRequests` | 컨트롤러 메서드 위 `@PreAuthorize` |
| 켜는 법 | `@EnableWebSecurity` | **`@EnableMethodSecurity(prePostEnabled = true)`** (없으면 `@PreAuthorize`가 무시됨) |
| 예 | `/question/**` → `permitAll()` | `@PreAuthorize("isAuthenticated()")` on `/question/create` |

- `/question/**`는 URL 단계에서 열려 있지만, `/question/create` 메서드에는 `@PreAuthorize("isAuthenticated()")`가 있습니다.
  → 비로그인 사용자는 목록과 상세는 볼 수 있고, 질문을 등록하려고 하면 **로그인 페이지로 이동**합니다.
- 자주 쓰는 식: `isAuthenticated()`, `isAnonymous()`, `hasRole('ADMIN')`, `permitAll`

---

## 4. "지금 로그인한 사람이 누구야?" Principal

```java
@PreAuthorize("isAuthenticated()")
@PostMapping("/create")
public String createQeustion(@Valid QuestionDto questionDto, BindingResult bindingResult,
                             Principal principal) {                    // ① 스프링이 자동으로 넣어 줌
    Member author = memberService.getMember(principal.getName());     // ② 이름 = username
    questionService.createQuestion(questionDto, author);              // ③ 작성자로 저장
```
데이터 흐름: **세션 → SecurityContext → `Principal` → `getName()`(username 문자열) → DB에서 `Member` 엔티티 조회 → `Question.author`에 연결 → INSERT 시 `member_id` FK로 저장**

### 작성자만 수정/삭제 (서버 측 검사)
```java
if (!question.getAuthor().getUsername().equals(principal.getName())) {
    throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "수정 권한이 없습니다.");
}
```
- 질문 수정/삭제는 `BAD_REQUEST`(400), 답변 수정은 `FORBIDDEN`(403)을 던집니다. 교수님 코드에서도 섞여 있습니다. 의미상으로는 **403 FORBIDDEN**이 맞습니다.

---

## 5. 화면에서의 시큐리티: `sec:` (thymeleaf-extras-springsecurity6)

```html
<html xmlns:sec="http://www.thymeleaf.org/extras/spring-security">

<li sec:authorize="isAnonymous()"><a href="/member/login">로그인</a></li>       <!-- 비로그인만 보임 -->
<li sec:authorize="isAuthenticated()"><a href="/member/logout">로그아웃</a></li>  <!-- 로그인만 보임 -->

<a sec:authorize="isAuthenticated()"
   th:if="${question.author != null and #authentication.getPrincipal().getUsername() == question.author.username}">수정</a>
```
- `#authentication.getPrincipal()`은 `loadUserByUsername`에서 돌려준 그 `User` 객체입니다.
- ⚠️ **화면에서 버튼을 숨기는 것은 보안이 아닙니다.** 주소창에 `/question/delete/3`을 직접 입력할 수 있기 때문입니다. 그래서 컨트롤러에서 **작성자를 다시 검사**합니다 (4번).

---

## 6. 로그아웃

```java
@GetMapping("/logout")   // header.html의 링크가 GET /member/logout
public String logout(HttpServletRequest request, HttpServletResponse response) {
    Authentication authentication = SecurityContextHolder.getContext().getAuthentication();
    if (authentication != null) {
        new SecurityContextLogoutHandler().logout(request, response, authentication);  // 세션 무효화 + 컨텍스트 비우기
    }
    return "redirect:/";
}
```
- `SecurityContextHolder.getContext().getAuthentication()`: 어디서든 **현재 인증 정보를 꺼내는 방법**입니다.
- 참고로 `http.logout(Customizer.withDefaults())`의 기본 로그아웃은 **POST `/logout`**입니다. 이 프로젝트는 GET `/member/logout`을 직접 만들어 사용합니다.

---

## 7. Auditing: 작성일·작성자 자동 기록 (시큐리티와 연결됨)

```
AuditConfig   @Configuration @EnableJpaAuditing  + @Bean AuditorAware<String>
BaseTimeEntity  @MappedSuperclass @EntityListeners(AuditingEntityListener.class)
                @CreatedDate created  (@Column(updatable=false)),  @LastModifiedDate updated
BaseEntity extends BaseTimeEntity
                @CreatedBy createdBy, @LastModifiedBy modifiedBy
AuditorAwareImpl.getCurrentAuditor() → SecurityContextHolder...getAuthentication().getName()
```
- **`@MappedSuperclass`**: 테이블은 만들지 않고, 필드만 자식 엔티티의 컬럼으로 물려줍니다.
- `Question`, `Answer`는 `BaseEntity`(시간 + 작성자)를, `Member`는 `BaseTimeEntity`(시간만)를 상속합니다. 회원가입은 로그인 전에 하니까 작성자가 없기 때문입니다.
- `@CreatedBy`의 값은 `AuditorAware`가 SecurityContext에서 꺼낸 **username**입니다. 비로그인 상태라면 `"anonymousUser"`가 됩니다.

---

## 8. 시험 직전 요약
- 로그인 흐름: **필터 → AuthenticationManager → `loadUserByUsername` → `matches` → SecurityContext(세션)**
- 우리가 구현하는 것은 `UserDetailsService.loadUserByUsername`. 반환값은 `new User(username, 해시비번, 권한목록)`
- 없는 사용자는 `UsernameNotFoundException`. 실패하면 `failureUrl`로 이동
- 권한 문자열은 `ROLE_` 접두사. `hasRole('ADMIN')` = `hasAuthority('ROLE_ADMIN')`
- `@PreAuthorize`는 **`@EnableMethodSecurity`가 있어야** 동작
- `Principal principal` → `principal.getName()` = username
- `sec:authorize="isAuthenticated()/isAnonymous()"`, `#authentication.getPrincipal().getUsername()`
- 화면에서 숨기는 것만으로는 부족하고, **서버에서 작성자를 다시 검사**
- `SecurityContextHolder.getContext().getAuthentication()`, `SecurityContextLogoutHandler`
- Auditing: `@EnableJpaAuditing`, `@MappedSuperclass`, `@EntityListeners`, `@CreatedDate`/`@LastModifiedDate`/`@CreatedBy`/`@LastModifiedBy`, `AuditorAware`

📖 공식 문서: https://docs.spring.io/spring-security/reference/servlet/authentication/passwords/form.html

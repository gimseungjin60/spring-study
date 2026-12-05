# Day 2 정답 · 해설 (⚠️ 다 풀고 나서 열기)

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ① | ② | ④ | ② | ④ | ③ | ③ | ① | ④ | ③ | ① | ④ | ② | ② | ③ |

## 해설
1. 필터는 DispatcherServlet과 컨트롤러 **앞**에서 실행됩니다. 막힌 요청은 컨트롤러에 도달하지 못합니다.
2. `@Bean public SecurityFilterChain filterChain(HttpSecurity http)` 형태로 등록합니다.
3. `loginPage`가 화면 URL입니다. `failureUrl`은 실패했을 때 이동하는 곳입니다.
4. `loginPage`만 지정하면 로그인 처리 URL도 같은 주소(POST)가 됩니다. 이 요청은 시큐리티 필터가 처리하며, 컨트롤러에는 POST 메서드가 없습니다.
5. 폼의 `name="username"`과 일치해야 필터가 값을 꺼낼 수 있습니다.
6. `/answer/**`는 permitAll 목록에 없어서 `anyRequest().authenticated()`에 걸립니다. 로그인하지 않은 사용자는 로그인 페이지로 리다이렉트됩니다. (에러 화면이 아닙니다. 만약 CSRF 토큰이 없었다면 그보다 앞의 CSRF 필터에서 403이 납니다.)
7. `anyRequest()`는 **마지막**에 둬야 합니다. 맨 앞에 두면 그 뒤의 규칙이 적용되지 않습니다.
8. 정적 리소스까지 막히면 로그인 화면의 디자인도 깨집니다.
9. CSRF 토큰이 없거나 맞지 않으면 **403**입니다.
10. BCrypt는 salt가 랜덤이라 같은 평문이라도 매번 결과가 다르고, 복호화할 수 없습니다. 그래서 `matches`로 비교합니다.
11. 저장할 때는 `encode`, 비교할 때는 `matches`를 씁니다.
12. `@AssertTrue`는 값이 true여야 통과합니다. `th:field` 체크박스는 숨은 `_registration` 표시값을 함께 보내서, 체크하지 않으면 스프링이 false로 채우므로 검증에 걸립니다. (참고: `@AssertTrue`는 값이 null이면 통과시킵니다. null까지 막으려면 `@NotNull`을 함께 붙여야 합니다.)
13. `@Valid` 파라미터 **바로 다음**에 `BindingResult`가 와야 합니다. ①처럼 앞에 두면 실행 중 에러(`IllegalStateException`), 아예 빼면 검증 실패 시 400 에러가 납니다. `BindingResult`는 인터페이스라 ③처럼 `new`로 만들 수도 없습니다.
14. `rejectValue`는 **필드 에러**를 등록하고, `reject`는 전역 에러를 등록합니다. 템플릿에서는 `th:errors="*{password2}"`로 표시됩니다.
15. 교수님 코드에서 unique는 `email`에만 있습니다. 그래서 username이 같아도 email이 다르면 가입됩니다. (내 Spring_A는 username에도 unique 추가)

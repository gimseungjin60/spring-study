# Day 3 정답 · 해설 (⚠️ 다 풀고 나서 열기)

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ③ | ① | ④ | ② | ① | ③ | ④ | ② | ① | ③ | ② | ④ | ① | ③ | ② | ④ | ② |

## 해설
1. `UserDetailsService`의 유일한 메서드입니다. `MemberService`가 이를 구현합니다.
2. 교수님 코드: `throw new UsernameNotFoundException("해당 사용자를 찾을 수 없습니다." + username);` (`EntityNotFoundException`은 `getMember`에서 사용)
3. 우리는 해시가 들어 있는 `User`를 돌려주기만 하고, 비교는 시큐리티(DaoAuthenticationProvider)가 `matches`로 합니다.
4. 시큐리티의 `User`는 `UserDetails`의 구현체입니다.
5. `MemberController.loginError()` → `model.addAttribute("loginErrorMsg", ...)` → `login.html`의 `th:if="${loginErrorMsg}"`. ② `POST /member/login`을 받는 컨트롤러 메서드는 없습니다(필터가 처리). ③ 어떤 아이디가 있는지 들키지 않도록 "아이디 또는 비밀번호를 확인해주세요" 한 문구만 보여 줍니다. ④ `UsernameNotFoundException`은 시큐리티가 받아서 로그인 실패로 처리하므로 500이 나지 않습니다.
6. `MemberRole.ADMIN.getValue()`는 `"ROLE_ADMIN"`입니다.
7. `hasRole`은 `ROLE_`을 자동으로 붙여 `ROLE_ADMIN`을 찾습니다. ① `hasRole('admin')`은 `ROLE_admin`을 찾는데, 권한 문자열은 대소문자를 구분하므로 통과하지 못합니다. ③ `hasAuthority`는 그대로 비교하므로 `ADMIN`을 찾아 통과하지 못합니다.
8. `@EnableMethodSecurity`가 없으면 `@PreAuthorize`는 아무 효과가 없습니다.
9. URL 단계는 통과하지만 메서드 보안에서 막힙니다. 비로그인 사용자라서 로그인 페이지로 보내집니다.
10. username 문자열입니다. 그래서 `memberService.getMember(principal.getName())`으로 `Member`를 다시 조회합니다.
11. `isAnonymous()`는 비로그인 사용자입니다. (`회원 가입`, `로그인` 메뉴)
12. 화면에서 숨기는 것은 편의 기능일 뿐 보안이 아닙니다. 서버 검사가 진짜 보안입니다.
13. `MemberController.logout`과 `AuditorAwareImpl`에서 이 방법을 씁니다.
14. `BaseTimeEntity`와 `BaseEntity`에 붙어 있습니다. `created`, `updated` 같은 필드가 question 테이블 등에 컬럼으로 들어갑니다.
15. `AuditorAwareImpl.getCurrentAuditor()` → `authentication.getName()`입니다. `@EnableJpaAuditing`과 `@EntityListeners(AuditingEntityListener.class)`가 있어야 동작합니다.
16. 이미 로그인해서 누구인지는 알지만 권한(`ROLE_ADMIN`)이 없으므로 **403 Forbidden**입니다. 로그인 페이지로 보내는 것(①)은 **비로그인** 사용자가 막혔을 때(9번)입니다.
17. 헤더 링크는 `href="/member/logout"`(GET)이고, `MemberController.logout()`이 `SecurityContextLogoutHandler().logout(...)`으로 세션 무효화 + SecurityContext 비우기를 합니다. 시큐리티 기본 로그아웃은 `POST /logout`이라 링크(GET)로는 쓸 수 없습니다(①).

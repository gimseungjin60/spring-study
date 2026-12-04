# Day 3 정답 · 해설 (⚠️ 다 풀고 나서 열기)

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ③ | ① | ④ | ② | ① | ③ | ④ | ② | ① | ③ | ② | ④ | ① | ③ | ② |

## 해설
1. `UserDetailsService`의 유일한 메서드입니다. `MemberService`가 이를 구현합니다.
2. 교수님 코드: `throw new UsernameNotFoundException("해당 사용자를 찾을 수 없습니다." + username);` (`EntityNotFoundException`은 `getMember`에서 사용)
3. 우리는 해시가 들어 있는 `User`를 돌려주기만 하고, 비교는 시큐리티(DaoAuthenticationProvider)가 `matches`로 합니다.
4. 시큐리티의 `User`는 `UserDetails`의 구현체입니다.
5. `MemberController.loginError()` → `model.addAttribute("loginErrorMsg", ...)` → `login.html`의 `th:if="${loginErrorMsg}"`
6. `MemberRole.ADMIN.getValue()`는 `"ROLE_ADMIN"`입니다.
7. `hasRole`은 `ROLE_`을 자동으로 붙입니다.
8. `@EnableMethodSecurity`가 없으면 `@PreAuthorize`는 아무 효과가 없습니다.
9. URL 단계는 통과하지만 메서드 보안에서 막힙니다. 비로그인 사용자라서 로그인 페이지로 보내집니다.
10. username 문자열입니다. 그래서 `memberService.getMember(principal.getName())`으로 `Member`를 다시 조회합니다.
11. `isAnonymous()`는 비로그인 사용자입니다. (`회원 가입`, `로그인` 메뉴)
12. 화면에서 숨기는 것은 편의 기능일 뿐 보안이 아닙니다. 서버 검사가 진짜 보안입니다.
13. `MemberController.logout`과 `AuditorAwareImpl`에서 이 방법을 씁니다.
14. `BaseTimeEntity`와 `BaseEntity`에 붙어 있습니다. `created`, `updated` 같은 필드가 question 테이블 등에 컬럼으로 들어갑니다.
15. `AuditorAwareImpl.getCurrentAuditor()` → `authentication.getName()`입니다. `@EnableJpaAuditing`과 `@EntityListeners(AuditingEntityListener.class)`가 있어야 동작합니다.

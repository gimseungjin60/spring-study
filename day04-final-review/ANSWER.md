# Day 4 모의고사 정답 · 해설 (⚠️ 다 풀고 나서 열기)

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ② | ① | ④ | ① | ③ | ② | ④ | ③ | ① | ② | ② | ③ | ③ | ② | ④ |

| 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 | 25 | 26 | 27 | 28 | 29 | 30 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ④ | ② | ① | ④ | ① | ② | ① | ③ | ③ | ① | ④ | ④ | ③ | ② | ① |

## 해설
1. basic 단계의 한계입니다. 이것을 해결하는 것이 interfaces 단계(DI)입니다.
2. 생성자 주입입니다. `setMaker()`를 쓰면 세터 주입입니다.
3. 객체를 `new`로 만드는 주도권이 컨테이너로 넘어갑니다.
4. 같은 타입의 빈이 여러 개일 때 이름으로 고릅니다. 교수님 코드에서는 `@Named("hyundai")`도 같은 역할로 썼습니다.
5. annotation 단계에서는 XML에 빈을 하나하나 적지 않고, 스캔 한 줄로 등록합니다.
6. 기본 빈 이름은 클래스명의 첫 글자를 소문자로 바꾼 것입니다. 그래서 `getBean("orderManager", ...)`로 꺼냅니다.
7. 롬복 `@RequiredArgsConstructor`는 생성자 주입이고, 스프링이 권장하는 방식입니다.
8. MySQL의 AUTO_INCREMENT입니다.
9. `@Column(length = 100)`이 글자 수 제한입니다.
10. FK(`question_id`)는 answer 테이블에 있습니다. `mappedBy`를 쓴 쪽은 주인이 아닙니다. 양방향이어도 주인은 **하나**뿐입니다.
11. `cascade = ALL`에 들어 있는 REMOVE 전파 덕분에 부모(질문)를 삭제하면 자식(답변)도 삭제됩니다. `orphanRemoval`은 질문의 `answerList`에서 **빠진** 답변을 지우는 설정입니다. ①은 `fetch`(로딩 시점) 이야기이고, ④는 방향이 거꾸로입니다.
12. 지연 로딩입니다. 프록시를 두었다가 실제로 사용할 때 SELECT가 실행됩니다.
13. Question.toString → answerList → Answer.toString → question → ... 이렇게 무한히 반복됩니다.
14. Like 쿼리 메서드는 `%`를 직접 붙여야 합니다. (`Containing`을 쓰면 자동으로 붙음)
15. 값이 없을 수 있으므로 `Optional`입니다. `orElseThrow`로 꺼냅니다.
16. 쿼리 메서드입니다. SQL은 JPA가 이름을 보고 만들고, 조건은 DB의 `where`에서 걸러집니다.
17. ①은 `create`, ④는 `validate`입니다.
18. 반환 타입이 `Page`라서 내용 조회(`limit`) 외에 전체 개수 `count` 쿼리가 한 번 더 나갑니다. `getTotalPages()` 같은 페이지 정보를 계산하려면 전체 개수가 필요하기 때문입니다 (Day 1). `show-sql`은 SQL을 **콘솔**에 출력하는 설정이고, `format_sql: true`와 함께 쓰면 보기 좋게 출력됩니다.
19. `@RestController` = `@Controller` + `@ResponseBody`입니다.
20. 뷰 이름 → `templates/` + 이름 + `.html`입니다.
21. Thymeleaf Layout Dialect입니다.
22. `th:fragment`로 정의하고 `th:replace`로 가져다 씁니다.
23. `@RequestParam`은 `?id=1` 같은 쿼리스트링 값입니다.
24. 302 리다이렉트입니다. 새로고침해도 POST가 다시 전송되지 않습니다 (PRG 패턴).
25. `th:object`와 `*{}` 선택 변수 식입니다.
26. `QuestionRepositoryTest`와 `AnswerRepositoryTest`가 이 방식입니다.
27. page는 0부터 시작하고, 최신순은 `desc("created")`입니다.
28. Day 2 내용입니다. 토큰이 없으면 403입니다. `th:action`을 쓴 폼은 토큰 hidden input이 **자동으로** 들어가지만, 교수님 `answer/modifyForm.html`처럼 `th:action`이 없는 폼은 직접 넣어야 합니다.
29. Day 3 내용입니다. 비밀번호 비교는 시큐리티가 합니다.
30. `Principal`에는 username만 있으므로 `Member` 엔티티를 다시 조회해서 연결합니다.

---

## 점수별 다음 행동
- **27점 이상**: 오답만 정리하고 푹 자기
- **20~26점**: 틀린 문항의 Day LESSON "시험 직전 요약"을 다시 읽기
- **20점 미만**: 1~26번(18번 제외)에서 많이 틀렸다면 Day 4 LESSON을 처음부터 한 번 더 읽고, 18·27~30번(페이징·시큐리티)을 틀렸다면 Day 1~3 퀴즈를 다시 풀기 (시험 비중이 가장 큼)

# Day 4 — 나머지 범위 한 장 정리 (30분) + 모의고사

> 페이징·시큐리티는 Day 1~3의 "시험 직전 요약"을 다시 보세요. 여기서는 **그 외 범위**를 정리합니다.
> ⚠️ 정확한 범위는 동기나 교수님 공지로 꼭 한 번 확인하세요.

---

## 1. DI / IoC: 자동차 판매 예제 3단계 (`common/` 패키지)

| 단계 | 코드 | 핵심 |
|---|---|---|
| ① basic | `OrderManager` 생성자 안에서 `maker = new KiaMaker();` | **강한 결합**: 현대차로 바꾸려면 OrderManager 코드를 고쳐야 함 |
| ② interfaces | `CarMaker` 인터페이스 + `OrderManager(CarMaker maker)` 생성자 / `setMaker()` | **의존성 주입(DI)**: 무엇을 쓸지 밖(main)에서 넣어 줌. 생성자 주입과 세터 주입 |
| ③ annotation | `@Component("hyundai")`, `@Service`, `@Autowired`, `@Qualifier("hyundai")` / `@Named`, `car-config.xml`의 `<context:component-scan>` | **스프링 컨테이너가 객체를 만들고 연결함 = IoC(제어의 역전)** |

- **IoC**: 객체의 생성과 연결을 개발자 코드가 아니라 **스프링 컨테이너**가 제어합니다.
- `<context:component-scan base-package="...">`는 해당 패키지에서 `@Component` 계열(`@Service`, `@Controller`, `@Repository`) 클래스를 찾아 **빈으로 등록**합니다.
- `new ClassPathXmlApplicationContext("car-config.xml")`로 컨테이너를 만들고 `context.getBean("orderManager", OrderManager.class)`로 꺼냅니다.
  → 빈 이름을 지정하지 않으면 **클래스명의 첫 글자를 소문자로** 바꾼 이름이 됩니다.
- 같은 타입(`CarMaker`)의 빈이 둘(hyundai, kia)이면 어떤 것을 넣을지 모호합니다. 그래서 **`@Qualifier("hyundai")`**(또는 `@Named`)로 지정합니다.
- 실제 SBB 코드는 **`@RequiredArgsConstructor` + `private final`**을 씁니다. Lombok이 final 필드의 생성자를 만들어 주므로 **생성자 주입**이 됩니다.

---

## 2. JPA 엔티티

```java
@Entity
public class Question extends BaseEntity {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY) private Long id;   // DB auto_increment에 위임
    @Column(length = 100, nullable = false) private String subject;
    @Column(columnDefinition = "TEXT") private String content;                  // 긴 글
    @OneToMany(fetch = LAZY, mappedBy = "question", cascade = ALL, orphanRemoval = true)
    private List<Answer> answerList;                                            // 읽기용 (주인 아님)
    @ManyToOne(fetch = LAZY) @JoinColumn(name = "member_id", nullable = false)
    private Member author;
}
public class Answer { @ManyToOne(fetch = LAZY) private Question question; ... }   // FK(question_id)를 가진 쪽 = 연관관계 주인
```
| 키워드 | 의미 |
|---|---|
| `mappedBy = "question"` | "FK는 Answer의 `question` 필드가 관리한다". 이쪽은 **주인이 아님** |
| `cascade = ALL` + `orphanRemoval = true` | 질문을 삭제하면 **답변도 함께 삭제** |
| `FetchType.LAZY` | 연관 객체를 **실제로 사용할 때** 조회 (지연 로딩) |
| `@ToString(exclude = "answerList")` | Question ↔ Answer가 서로 toString을 부르는 **무한 루프 방지** |
| `@Enumerated(EnumType.STRING)` | enum을 이름 문자열로 저장 |

## 3. Repository · 쿼리 메서드

```java
public interface QuestionRepository extends JpaRepository<Question, Long> {   // <엔티티, PK 타입>
    Question findBySubject(String subject);
    Optional<Question> findBySubjectAndContent(String subject, String content);
    List<Question> findBySubjectLike(String subject);      // 호출: findBySubjectLike("%SBB%")  ← %는 직접!
}
```
- 메서드 이름을 분석해 SQL을 자동으로 생성합니다 (`findBy` + 필드명 + `And/Or/Like...`).
- `findById()`는 **`Optional`**을 반환합니다 → `.orElseThrow(() -> new EntityNotFoundException(...))`
- 기본 제공: `save`, `findAll`, `findById`, `count`, `delete`, `deleteById`

## 4. 테스트
- `@SpringBootTest`: 스프링 컨테이너 전체를 띄우고 `@Autowired`로 빈을 받아 테스트합니다.
- `@Test`, `assertEquals(기대값, 실제값)`, `assertNotNull`
- 테스트에 `@Transactional`을 붙이면 테스트가 끝난 뒤 **롤백**됩니다.

## 5. 설정 (`application.yml`)
| 설정 | 의미 |
|---|---|
| `ddl-auto: update` | 엔티티 변경을 테이블에 반영하고 데이터는 유지 (`create`는 매번 삭제 후 생성) |
| `show-sql: true` / `format_sql: true` | 실행되는 SQL을 콘솔에 보기 좋게 출력 |
| `CamelCaseToUnderscoresNamingStrategy` | `memberId` → `member_id` |
| `open-in-view: true` | 화면 렌더링이 끝날 때까지 영속성 컨텍스트 유지 (LAZY 로딩 가능) |
| `thymeleaf.cache: false` + devtools | 수정 사항을 바로 반영 |

## 6. 컨트롤러 · Thymeleaf
| 코드 | 의미 |
|---|---|
| `@Controller` + `return "question/list"` | `templates/question/list.html` 렌더링 |
| `@RestController` (= `@Controller` + `@ResponseBody`) | 반환 객체를 **JSON**으로 응답 (`DataController`) |
| `return "redirect:/question/list"` | 브라우저에 **새 GET 요청**을 지시 (등록 후 새로고침해도 중복 등록되지 않음) |
| `@PathVariable("id")` | `/question/{id}`의 경로 값 |
| `@RequestParam("page")` | `?page=1` 같은 쿼리스트링 값 |
| `layout:decorate="~{layouts/layout}"` | 공통 레이아웃을 틀로 사용 |
| `layout:fragment="content"` | 레이아웃의 content 자리에 이 페이지 내용을 끼워 넣음 |
| `th:replace="~{fragments/header::header}"` | header.html의 `th:fragment="header"`로 교체 |
| `th:object="${dto}"` + `th:field="*{subject}"` | 폼과 DTO 필드를 연결 (name, id, value 자동 생성) |
| `#fields.hasErrors('subject')`, `th:errors` | 검증 에러 표시 |
| `@{|/question/${question.id}|}` | URL과 리터럴 치환 |
| `#temporals.format(date, 'yyyy-MM-dd HH:mm')` | 날짜 포맷 |

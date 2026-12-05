# Day 4 모의고사: 전 범위 (객관식 30문항 · 50분)

> 실제 시험처럼 시간을 재고, 아무것도 보지 않고 풀기

**1.** `OrderManager` 생성자 안에서 `maker = new KiaMaker();`로 직접 객체를 만들 때의 문제점은?
① 실행 속도가 느려진다
② 제조사를 바꾸려면 `OrderManager` 코드를 직접 고쳐야 한다 (강한 결합)
③ 컴파일되지 않는다
④ DB 연결이 필요하다

**2.** `OrderManager(CarMaker maker)`처럼 필요한 객체를 생성자로 받아 쓰는 기법은?
① 의존성 주입(DI)  ② 상속  ③ 메서드 오버라이딩  ④ 직렬화

**3.** IoC(제어의 역전)에 대한 설명으로 옳은 것은?
① 클래스가 인터페이스를 상속하는 것
② 예외를 상위 메서드로 던지는 것
③ 객체를 DB에 저장하는 것
④ 객체의 생성과 연결을 개발자 코드가 아닌 스프링 컨테이너가 제어하는 것

**4.** `CarMaker`를 구현한 빈이 `hyundai`, `kia` 두 개일 때, 주입할 빈을 이름으로 지정하는 어노테이션은?
① `@Qualifier("hyundai")`  ② `@Service`  ③ `@Bean`  ④ `@Value`

**5.** `car-config.xml`의 `<context:component-scan base-package="com.mysite.sbb.common.annotation.code"/>`의 역할은?
① XML 파일을 암호화한다
② DB 테이블을 만든다
③ 지정한 패키지에서 `@Component` 계열 클래스를 찾아 빈으로 등록한다
④ 컨트롤러 URL을 매핑한다

**6.** `@Service public class OrderManager`의 빈 이름을 따로 지정하지 않았다면 기본 빈 이름은?
① `OrderManager`  ② `orderManager`  ③ `order_manager`  ④ `manager`

**7.** `@RequiredArgsConstructor`와 `private final QuestionService questionService;`를 함께 쓰는 방식은?
① 필드 주입
② 세터 주입
③ 주입되지 않는다
④ Lombok이 final 필드의 생성자를 만들어 생성자 주입이 된다

**8.** `@GeneratedValue(strategy = GenerationType.IDENTITY)`의 의미는?
① UUID를 생성한다
② 개발자가 id를 직접 넣어야 한다
③ 기본키 생성을 DB의 auto_increment에 맡긴다
④ 시퀀스 테이블을 사용한다

**9.** `@Column(columnDefinition = "TEXT")`의 의미는?
① 컬럼 타입을 TEXT로 지정한다 (긴 글)  ② 글자 수를 100으로 제한한다  ③ null을 금지한다  ④ unique 제약을 건다

**10.** `Question`(`@OneToMany(mappedBy = "question")`)과 `Answer`(`@ManyToOne Question question`)에서 외래키(FK)를 가진 연관관계의 주인은?
① Question  ② Answer  ③ 둘 다 주인이다 (양방향이므로)  ④ 둘 다 아니다

**11.** `answerList`에 붙은 `cascade = CascadeType.ALL, orphanRemoval = true`의 효과는?
① 질문을 조회하면 답변을 항상 즉시 로딩한다
② 질문을 삭제하면 달린 답변도 함께 삭제된다
③ 아무 효과가 없다
④ 답변을 삭제하면 질문도 삭제된다

**12.** `FetchType.LAZY`에 대한 설명으로 옳은 것은?
① 엔티티를 조회할 때 연관 엔티티를 즉시 조인한다
② 연관 엔티티를 저장하지 않는다
③ 연관 엔티티를 실제로 사용할 때 조회한다
④ 읽기 전용으로 만든다

**13.** `Question`에 `@ToString(exclude = "answerList")`를 붙인 이유는?
① JSON 변환을 위해
② answerList를 DB에 저장하지 않기 위해
③ 양방향 참조로 toString이 무한히 호출되는 것(StackOverflowError)을 막기 위해
④ 보안을 위해

**14.** `findBySubjectLike`로 제목에 "SBB"가 **포함된** 질문을 찾으려면 넘겨야 할 인자는?
① `"SBB"`  ② `"%SBB%"`  ③ `"*SBB*"`  ④ `"?SBB?"`

**15.** `questionRepository.findById(1L)`의 반환 타입은?
① `Question`  ② `List<Question>`  ③ `Page<Question>`  ④ `Optional<Question>`

**16.** `Optional<Question> findBySubjectAndContent(String subject, String content);`에 대한 설명으로 옳은 것은?
① SQL을 직접 작성해야 동작한다
② 컴파일 에러가 난다
③ 전체를 조회한 뒤 자바에서 거른다
④ 메서드 이름을 분석해 `where subject=? and content=?` 쿼리를 만든다

**17.** `spring.jpa.hibernate.ddl-auto: update`의 의미는?
① 실행할 때마다 테이블을 삭제하고 새로 만든다
② 엔티티 변경 사항을 테이블에 반영하고 기존 데이터는 유지한다
③ 아무것도 하지 않는다
④ 엔티티와 테이블이 다르면 에러만 낸다

**18.** `show-sql: true`를 켜 두고 `questionRepository.findAll(pageable)`(반환 타입 `Page<Question>`)을 한 번 호출하면 콘솔에 SQL이 2개 찍힌다. 두 SQL로 옳은 것은?
① 한 페이지 분량(10개)만 가져오는 `select ... limit` + 전체 개수를 세는 `select count(*)`
② 질문을 가져오는 select + 답변을 가져오는 select
③ 질문을 저장하는 insert + 질문을 가져오는 select
④ 현재 페이지 select + 다음 페이지를 미리 가져오는 select

**19.** `@RestController`의 메서드가 `Point` 객체를 반환하면?
① `point.html`을 렌더링한다
② 404 에러가 난다
③ 리다이렉트한다
④ 객체를 JSON으로 바꿔 응답 본문에 담는다

**20.** `@Controller`의 메서드가 `return "question/list";`를 하면?
① `templates/question/list.html`을 렌더링한다
② "question/list" 문자열을 그대로 응답한다
③ `/question/list` URL로 리다이렉트한다
④ `static/question/list.html`을 보낸다

**21.** `layout:decorate="~{layouts/layout}"`과 `layout:fragment="content"`의 의미는?
① 레이아웃 파일을 삭제한다
② 공통 레이아웃(layout.html)을 틀로 쓰고, content 영역에 이 페이지 내용을 넣는다
③ CSS만 가져온다
④ JS를 비활성화한다

**22.** `<header th:replace="~{fragments/header::header}">`의 의미는?
① `fragments/header.html`의 `th:fragment="header"` 부분으로 이 태그를 교체한다
② header라는 변수를 출력한다
③ 헤더를 숨긴다
④ HTTP 응답 헤더를 설정한다

**23.** `@GetMapping("/{id}")`에서 경로의 id 값을 받는 어노테이션은?
① `@RequestParam("id")`  ② `@RequestBody`  ③ `@PathVariable("id")`  ④ `@ModelAttribute("id")`

**24.** 질문 등록 후 `return "redirect:/question/list";`를 하면?
① 서버 내부에서 이동하고 URL은 그대로다
② `redirect.html` 템플릿을 렌더링한다
③ 브라우저에 `/question/list`로 새 GET 요청을 하라고 응답한다
④ 404 에러가 난다

**25.** `<form th:object="${memberDto}">` 안의 `<input th:field="*{username}">`의 역할은?
① `memberDto.username`과 input을 연결한다 (name, id, value 자동 생성)
② username이라는 전역 변수를 만든다
③ DB를 직접 조회한다
④ 필수 입력 검증을 한다

**26.** `@SpringBootTest`에 대한 설명으로 옳은 것은?
① 스프링 없이 순수 자바로 테스트한다
② 테스트를 건너뛴다
③ 애플리케이션을 배포한다
④ 스프링 컨테이너를 띄우고 빈을 `@Autowired`로 받아 테스트한다

**27.** 최신 글 순서로 한 페이지에 10개씩 보여 주는 `Pageable`은?
① `PageRequest.of(1, 10)`
② `PageRequest.of(0, 10, Sort.by(Sort.Order.asc("created")))`
③ `PageRequest.of(10, 0, Sort.by(Sort.Order.desc("created")))`
④ `PageRequest.of(page, 10, Sort.by(Sort.Order.desc("created")))`

**28.** CSRF 보호가 켜진 상태에서 `th:action` **없이** 작성한 POST 폼(예: `answer/modifyForm.html`)에 직접 넣어야 하는 것은?
① `<input name="csrf" value="true">`
② 쿠키 삭제 코드
③ `<input type="hidden" th:name="${_csrf.parameterName}" th:value="${_csrf.token}">`
④ `th:csrf="on"`

**29.** 폼 로그인의 처리 순서로 옳은 것은?
① `loadUserByUsername` → 필터 → `matches` → 컨트롤러
② 로그인 필터 → AuthenticationManager → `loadUserByUsername` → `matches` → SecurityContext 저장
③ 컨트롤러 → 서비스 → `matches` → 필터
④ `matches` → `loadUserByUsername` → 필터 → SecurityContext 저장

**30.** 로그인한 사용자를 질문 작성자로 저장하는 흐름으로 옳은 것은?
① `principal.getName()` → `memberService.getMember()`로 `Member` 조회 → `Question.author`에 설정 → `save`
② `principal`을 그대로 `Question.author`에 넣는다
③ 폼의 hidden input으로 작성자 id를 받는다
④ `MemberDto`를 `Question.author`에 넣는다

---

## 답안표

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|   |   |   |   |   |   |   |   |   |    |    |    |    |    |    |

| 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 | 25 | 26 | 27 | 28 | 29 | 30 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|    |    |    |    |    |    |    |    |    |    |    |    |    |    |    |

점수: __ / 30

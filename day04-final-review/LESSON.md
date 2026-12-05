# Day 4: 나머지 범위를 차근차근 (약 45분)

오늘은 페이징과 시큐리티를 **뺀 나머지 범위**를 처음부터 끝까지 이야기하듯 정리해요.
수업 시간에 따라 쳐 본 코드인데 "왜 이렇게 쓰는지"는 흐릿했던 부분들이에요. 그 "왜"를 채우는 게 오늘 목표예요.

읽는 방법은 이렇게 해 주세요.
- 코드 블록이 나오면 **코드 위 설명 → 코드 → 코드 아래 번호 해설** 순서로 읽어요.
- 섹션 끝의 **✋ 확인 질문**은 정답을 열기 전에 꼭 스스로 먼저 답해 보세요. 입으로 말해 봐도 좋아요.
- 모든 코드는 교수님 코드(`SBB_2026`)를 그대로 가져왔어요.

> ⚠️ 정확한 시험 범위는 동기나 교수님 공지로 한 번 확인하세요. 이 문서는 교수님 커밋 기록을 기준으로 만들었어요.

---

## 1. DI와 IoC: 자동차 판매 이야기 (`common/` 패키지)

교수님이 학기 초에 자동차 예제를 3단계(basic → interfaces → annotation)로 보여 주신 이유는 딱 하나예요.
<strong>"스프링이 왜 필요한가?"</strong>를 직접 느끼게 하려는 거예요.
등장인물은 세 명이에요. 차를 파는 **판매상**(`OrderManager`), 차를 만드는 **제조사**(`HyundaiMaker`, `KiaMaker`), 그리고 오가는 **돈**(`Money`)과 **차**(`Car`)예요.

![그림 1. DI 3단계 한눈에 보기](img/01-di-3steps.svg)

그림에서 **`new`를 누가 하는지**를 보세요. 1단계는 판매상이 직접, 2단계는 main이, 3단계는 스프링 컨테이너가 해요. 이 주인이 바뀌는 흐름이 바로 IoC예요.

### 1-1. 1단계 basic: 판매상이 제조사를 직접 고른다

먼저 아래 코드가 무슨 일을 하는지 볼게요.
판매상이 생성자 안에서 **기아 제조사 객체를 직접 `new`로 만들어** 들고 있다가, 주문이 오면 그 제조사에게 차를 사 오는 코드예요.

```java
public class OrderManager {
//    private HyundaiMaker maker;
    private KiaMaker maker;

    public OrderManager() {
//        maker = new HyundaiMaker();
        maker = new KiaMaker();
    }

    public void order(){
        Money money = new Money(1000);
        System.out.println("판매상(입금) : " + money.getAmount());
        Car car = maker.sell(money);
        System.out.println("판매상(인수) : " + car.getName());
    }
}
```

1. `private KiaMaker maker;`: 필드의 타입이 **`KiaMaker`라는 구체적인 클래스**예요.
2. `maker = new KiaMaker();`: 판매상이 **직접** 기아 제조사를 만들어요.
3. 주석 처리된 두 줄(`HyundaiMaker`)이 중요해요. 현대차로 바꾸고 싶을 때마다 **판매상 코드의 필드 타입과 `new` 부분을 직접 고쳐야** 한다는 뜻이에요.
4. `order()`: 1000원을 내고 `maker.sell(money)`로 차를 받아요.

**무엇이 불편할까요?** 이런 상태를 <strong>강한 결합(결합도가 높다)</strong>이라고 해요.
**결합도**는 "한 클래스가 다른 클래스에 얼마나 꽉 묶여 있나"를 말해요.
비유하자면 **벽에 납땜된 전구**예요. 전구를 바꾸려면 벽을 뜯어야 하죠.
제조사 하나 바꾸려고 판매상을 뜯어고쳐야 하는 것도 똑같아요.
→ 그래서 다음 단계로 넘어가요.

### 1-2. 2단계 interfaces: 제조사를 밖에서 넣어 준다

해결책은 두 가지예요.
첫째, 제조사들이 공통으로 지키는 약속(**인터페이스**)을 만들어요.
둘째, 판매상은 제조사를 직접 만들지 않고 **밖에서 받기만** 해요.

아래는 그 "약속"이에요. "제조사라면 누구나 돈을 받고 차를 파는 `sell` 메서드를 가져야 한다"는 뜻이에요.

```java
public interface CarMaker {
    public Car sell(Money money);
}
```

1. `interface CarMaker`: 구현 내용 없이 **메서드 모양만** 정해 둔 약속이에요.
2. `HyundaiMaker`와 `KiaMaker`는 둘 다 `implements CarMaker`로 이 약속을 지켜요.

이제 판매상은 아래처럼 바뀌어요. 이 코드는 **어떤 제조사든 생성자나 세터로 받아서** 그 제조사에게 주문하는 판매상이에요.

```java
public class OrderManager {
    private CarMaker maker;

    public OrderManager(CarMaker maker) {
        this.maker = maker;
    }

    public void setMaker(CarMaker maker) {
        this.maker = maker;
    }
    ...
}
```

1. `private CarMaker maker;`: 필드 타입이 구체 클래스가 아니라 **인터페이스**예요. 현대든 기아든 다 담을 수 있어요.
2. `OrderManager(CarMaker maker)`: 제조사를 **생성자로 받아요.** 이것을 **생성자 주입**이라고 해요.
3. `setMaker(CarMaker maker)`: 나중에 세터로 바꿔 끼울 수도 있어요. 이것은 **세터 주입**이에요.

그럼 누가 제조사를 만들어서 넣어 줄까요? 아래 `main`이 그 일을 해요. 제조사를 만들고 판매상에게 꽂아 주는 "조립" 코드예요.

```java
public class InterfaceMain {
    public static void main(String[] args) {
        CarMaker maker = new HyundaiMaker();
        OrderManager orderManager = new OrderManager(maker);
//        orderManager.setMaker(maker);
        orderManager.order();
    }
}
```

1. `new HyundaiMaker()`: 제조사를 `main`에서 만들어요.
2. `new OrderManager(maker)`: 만든 제조사를 판매상에게 **넣어 줘요**.
3. 기아로 바꾸고 싶으면 **`main`의 한 줄만** 바꾸면 돼요. 판매상 코드는 손대지 않아요.

이렇게 **필요한 객체(의존 객체)를 내가 만들지 않고 밖에서 넣어 받는 것**을 <strong>DI(Dependency Injection, 의존성 주입)</strong>라고 해요.
비유하자면 **콘센트에 꽂는 전구**예요. 전구(제조사)를 빼서 다른 걸 꽂기만 하면 되죠.

**아직 남은 불편함:** 결국 `main`에서 개발자가 `new`로 만들고 연결하고 있어요.
객체가 수십, 수백 개가 되면 이 조립 코드가 엄청나게 커져요.
→ "조립까지 누가 대신 해 주면 좋겠다" 해서 3단계로 가요.

### 1-3. 3단계 annotation: 스프링이 만들고 연결한다

여기서 새 용어가 두 개 나와요.
- **컨테이너**(스프링 컨테이너, `ApplicationContext`): 객체를 대신 만들고 보관하고 서로 연결해 주는 **스프링의 공장 겸 창고**예요.
- **빈(Bean)**: 그 컨테이너가 만들어서 관리하는 객체 하나하나예요. 창고에 진열된 상품이라고 생각하면 돼요.

먼저 제조사 쪽이에요. 아래 코드는 "이 클래스를 빈으로 만들어 주고, 이름은 `kia`로 해 줘"라고 스프링에게 표시해 두는 코드예요.

```java
@Component("kia")
public class KiaMaker implements CarMaker {
    @Override
    public Car sell(Money money) { ... }
}
```

1. `@Component("kia")`: "이 클래스는 빈 후보야. 빈 이름은 `kia`"라는 표시예요. `HyundaiMaker`에는 `@Component("hyundai")`가 붙어 있어요.
2. 이 표시만으로는 아무 일도 안 일어나요. 누군가 이 표시를 **찾으러 와야** 해요. 그게 아래 component-scan이에요.

다음은 판매상이에요. 판매상도 빈이 되고, 필요한 제조사를 스프링에게 <strong>"넣어 줘(`@Autowired`)"</strong>라고 요청하는 코드예요.

```java
@Service
public class OrderManager {

    @Autowired
    @Named("hyundai")
    private CarMaker maker;

    @Autowired
    public OrderManager(@Qualifier("hyundai") CarMaker maker) {
        this.maker = maker;
    }
    ...
}
```

1. `@Service`: `@Component`와 같은 역할이에요. "서비스 역할"이라는 이름표만 다를 뿐이에요. 같은 계열로 `@Controller`와 `@Repository`도 있어요.
2. 빈 이름을 따로 안 적었어요. 그러면 기본 이름은 **클래스명의 첫 글자를 소문자로** 바꾼 `orderManager`가 돼요.
3. `@Autowired`: "이 자리에 맞는 빈을 컨테이너에서 찾아 넣어 줘"라는 뜻이에요.
4. **문제 상황:** `CarMaker` 타입의 빈이 `hyundai`와 `kia` **두 개**예요. 스프링 입장에서는 "둘 중 뭘 넣으라는 거지?"가 돼요. 그냥 두면 어떤 빈을 넣을지 정하지 못해 **에러가 나요.**
   (정확히는 `@Autowired`는 먼저 **타입**으로 찾고, 후보가 여럿이면 필드·매개변수 **이름**과 같은 이름의 빈을 골라요. 여기서는 이름이 `maker`라서 맞는 빈이 없으니 `NoUniqueBeanDefinitionException` 에러가 나요.)
5. `@Qualifier("hyundai")`: 그래서 **빈 이름으로 콕 집어** 줘요. 필드에 붙은 `@Named("hyundai")`(`jakarta.inject` 표준)도 같은 역할이에요.
6. 교수님 코드는 비교해 보라고 필드 주입과 생성자 주입을 **둘 다** 써 두셨어요. 실제로는 보통 하나만 써요.

마지막으로 컨테이너를 켜고 빈을 꺼내는 코드예요. XML 설정 파일을 읽어 컨테이너를 만들고, 거기서 판매상 빈을 이름으로 꺼내 주문해요.

```xml
<context:component-scan base-package="com.mysite.sbb.common.annotation.code" />
```

```java
ApplicationContext context =
        new ClassPathXmlApplicationContext("car-config.xml");
OrderManager orderManager = context.getBean("orderManager", OrderManager.class);
orderManager.order();
```

1. `component-scan`: 지정한 **패키지를 훑어서** `@Component` 계열이 붙은 클래스를 찾아 **빈으로 등록**해요. 창고 직원이 "입고" 스티커가 붙은 상자만 골라 진열하는 것과 같아요.
2. `new ClassPathXmlApplicationContext("car-config.xml")`: 이 XML을 읽어 **컨테이너를 켜요.** 이때 빈들이 만들어지고 `@Autowired` 자리가 채워져요.
3. `getBean("orderManager", OrderManager.class)`: 기본 빈 이름 `orderManager`로 판매상을 꺼내요.
4. 이제 우리 코드 어디에도 `new HyundaiMaker()`가 없어요. **만들고 연결하는 일을 스프링이 다 했어요.**

![그림 2. 컨테이너가 빈을 만들고 꺼내 주는 과정](img/02-container-scan.svg)

그림에서 ②의 <strong>"→ 빈 등록 / → 무시"</strong>를 보세요. 어노테이션이 붙은 클래스만 창고(컨테이너)에 들어가고, ③에서는 `new` 없이 이름으로 꺼내 써요.

이렇게 객체를 만들고 연결하는 **주도권(제어권)이 개발자 코드에서 스프링 컨테이너로 넘어간 것**을 <strong>IoC(Inversion of Control, 제어의 역전)</strong>라고 해요.
비유하자면 내가 장 봐서 요리하던 것(직접 `new`)에서 **식당에 주문만 하는 것**(필요하다고 선언만)으로 바뀐 거예요.
IoC는 "제어권이 넘어갔다"는 큰 개념이고, DI는 그걸 실현하는 구체적인 방법(넣어 주기)이에요.

### 1-4. SBB 프로젝트에서는 이렇게 쓴다

실제 게시판 코드에는 XML이 없어요. 스프링 부트는 `@SpringBootApplication`이 붙은 `SbbApplication`의 패키지(`com.mysite.sbb`)와 그 아래를 **자동으로 component-scan** 하기 때문이에요.
주입은 아래처럼 해요. 컨트롤러가 필요한 서비스를 생성자로 주입받는 코드예요.

```java
@Controller
@RequiredArgsConstructor
public class QuestionController {
    private final QuestionService questionService;
    private final MemberService memberService;
    ...
}
```

1. `private final`: 한 번 넣으면 바꿀 수 없는 필드예요.
2. `@RequiredArgsConstructor`: Lombok이 **final 필드를 받는 생성자를 자동으로** 만들어 줘요.
3. 생성자가 하나뿐이면 스프링은 `@Autowired`가 없어도 그 생성자로 주입해요. 결국 이건 **생성자 주입**이에요.
4. **왜 생성자 주입을 권장할까요?** `final`을 쓸 수 있어서 실수로 바뀌지 않고, 객체가 만들어지는 순간 필요한 게 다 들어 있어서 "빈 채로 쓰다가 NullPointerException"이 날 일이 없어요.

✋ **확인 질문:** `CarMaker` 빈이 `hyundai`와 `kia` 두 개일 때, `@Qualifier` 없이 `@Autowired private CarMaker maker;`만 쓰면 어떻게 될까요? 그리고 `OrderManager`의 기본 빈 이름은 무엇인가요?
<details><summary>정답 보기</summary>

같은 타입의 빈이 둘이라 어느 것을 넣을지 정하지 못해 에러가 나요. 그래서 `@Qualifier("hyundai")`(또는 `@Named`)로 이름을 지정해요. 기본 빈 이름은 클래스명 첫 글자를 소문자로 바꾼 `orderManager`예요.
</details>

---

## 2. JPA 엔티티: 자바 클래스가 DB 테이블이 되기까지

**JPA**는 자바 객체를 DB 테이블에 저장하고 꺼내 주는 표준 기술이에요. 스프링 부트에서는 **Hibernate**가 실제로 그 일을 해요.
<strong>엔티티(Entity)</strong>는 "DB 테이블과 짝지어진 자바 클래스"예요.
비유하면 엔티티 클래스는 <strong>엑셀 표의 머리글(열 이름)</strong>이고, 객체 하나는 **표의 한 줄**이에요.
그리고 객체를 DB에 저장해서 프로그램이 꺼져도 남게 하는 것을 <strong>영속성(persistence)</strong>이라고 해요. JPA의 P가 바로 이거예요.

아래는 `Question` 엔티티예요. "question 테이블을 이런 열들로 만들고, 이 클래스와 짝지어 줘"라는 코드예요.

```java
@Entity
public class Question extends BaseEntity {

    @Id  // 기본기 설정
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id; // 아이디

    @Column(length = 100, nullable = false)
    private String subject; // 질문 제목

    @Column(columnDefinition = "TEXT")
    private String content; // 질문 내용
    ...
}
```

1. `@Entity`: "이 클래스는 테이블과 짝이야"라는 표시예요. 이게 없으면 JPA가 이 클래스를 무시해요.
2. `@Id`: 이 필드가 <strong>기본키(PK)</strong>예요. 기본키는 한 줄을 다른 줄과 구별하는 고유 번호예요. 주민등록번호 같은 거죠.
3. `@GeneratedValue(strategy = GenerationType.IDENTITY)`: id 값을 우리가 넣지 않고 **DB의 auto_increment(자동 증가)에 맡겨요.** 저장할 때마다 1, 2, 3...이 자동으로 붙어요. 그래서 `Question.builder()`로 객체를 만들 때 id를 안 넣는 거예요 (`builder()`는 바로 아래 Lombok에서 설명해요).
4. `@Column(length = 100, nullable = false)`: 제목 열은 **최대 100글자**이고 **비어 있으면 안 돼요(NOT NULL)**.
5. `@Column(columnDefinition = "TEXT")`: 열의 DB 타입을 **TEXT**로 지정해요. 문자열은 기본적으로 길이 제한이 있는 VARCHAR 계열로 만들어지는데, 질문 본문은 길 수 있어서 긴 글용 TEXT로 바꾼 거예요.
6. `extends BaseEntity`: 작성일, 수정일, 작성자 같은 공통 열은 부모에게서 물려받아요 (Day 3 Auditing).

**왜 이렇게 할까요?** SQL로 `CREATE TABLE`이나 `INSERT`를 직접 쓰지 않아도 돼요. 자바 객체만 다루면 JPA가 SQL을 만들어 주니까요.
`Member`의 `@Enumerated(EnumType.STRING)`도 같은 맥락이에요. enum을 순서 번호가 아니라 `"CSE"` 같은 **이름 문자열**로 저장하라는 뜻이에요 (Day 2).

**엔티티 위에 붙은 Lombok 어노테이션들**
실제 `Question` 클래스 위에는 `@Getter @Setter @ToString(exclude = "answerList") @NoArgsConstructor @AllArgsConstructor @Builder`가 붙어 있어요. <strong>Lombok</strong>은 반복되는 자바 코드를 컴파일할 때 자동으로 만들어 주는 도구예요.
- `@Getter` / `@Setter`: 모든 필드의 `getXxx()` / `setXxx()`를 만들어요. Thymeleaf의 `question.subject`도 사실은 `getSubject()` 호출이에요.
- `@NoArgsConstructor`: 매개변수 없는 기본 생성자예요. **JPA가 DB에서 꺼낸 값으로 엔티티 객체를 만들 때 필요해요.**
- `@AllArgsConstructor`: 모든 필드를 받는 생성자예요. `@Builder`가 내부에서 이걸 써요.
- `@Builder`: `Question.builder().subject("제목").content("내용").build()`처럼 **필드 이름을 보면서** 객체를 만드는 방식(빌더 패턴)을 만들어 줘요. 넣지 않은 필드(id 등)는 비워 둬요.
- `@Data`(`QuestionDto`에 붙음): `@Getter` + `@Setter` + `@ToString` + `@EqualsAndHashCode` + `@RequiredArgsConstructor`를 한 번에 붙인 것이에요.

✋ **확인 질문:** `@GeneratedValue(strategy = GenerationType.IDENTITY)`가 붙은 id는 누가 값을 정하나요? 그리고 `@Column(length = 100)`과 `@Column(columnDefinition = "TEXT")`는 각각 무슨 뜻인가요?
<details><summary>정답 보기</summary>

DB의 auto_increment가 정해요 (개발자가 넣지 않아요). `length = 100`은 최대 100글자 제한이고, `columnDefinition = "TEXT"`는 그 열의 타입을 긴 글을 담는 TEXT로 지정하는 거예요.
</details>

---

## 3. 연관관계: 질문 하나에 답변 여러 개

질문 하나에는 답변이 여러 개 달려요. DB에서는 이 관계를 <strong>외래키(FK, Foreign Key)</strong>로 표현해요.
FK는 **"나는 저 테이블의 몇 번 줄과 연결돼 있어"라고 적어 두는 열**이에요.
비유하자면 답변마다 붙은 **"3번 질문의 답변입니다" 꼬리표**예요.
중요한 점은 꼬리표가 **답변 쪽**에 붙는다는 거예요. 질문 한 줄에 답변 번호 100개를 적을 수는 없지만, 답변 한 줄에 질문 번호 하나는 적을 수 있으니까요.
그래서 FK(`question_id`)는 **answer 테이블**에 생겨요.

![그림 3. 테이블 3개와 FK 관계](img/03-tables-fk.svg)

그림에서 **주황색 FK 열**과 화살표 방향을 보세요. 화살표는 모두 "N쪽 → 1쪽"으로 향하고, FK는 항상 N쪽(answer, question) 테이블에 있어요.

아래 두 코드는 이 관계를 양쪽 엔티티에 적은 거예요. 먼저 답변 쪽이에요. "답변 여러 개가 질문 하나에 속한다"를 표현해요.

```java
public class Answer extends BaseEntity {
    @ManyToOne(fetch = FetchType.LAZY)
    private Question question;
    ...
}
```

1. `@ManyToOne`: 답변(Many) 여러 개가 질문(One) 하나에 연결돼요.
2. 이 필드 때문에 answer 테이블에 **`question_id` FK 열**이 생겨요.
3. FK를 실제로 가지고 관리하는 쪽을 **연관관계의 주인**이라고 해요. 여기서는 **`Answer`가 주인**이에요.

다음은 질문 쪽이에요. "이 질문에 달린 답변 목록도 자바에서 꺼내 보고 싶다"를 표현해요.

```java
@ToString(exclude = "answerList")
public class Question extends BaseEntity {
    @OneToMany(fetch = FetchType.LAZY, mappedBy = "question",  cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Answer> answerList;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name="member_id",  nullable = false)
    private Member author;
}
```

1. `@OneToMany`: 질문 하나(One)에 답변 여러 개(Many)예요.
2. `mappedBy = "question"`: "FK는 내가 아니라 **`Answer` 클래스의 `question` 필드**가 관리해"라는 뜻이에요. 즉 **이쪽은 주인이 아니고**, 조회용 거울이에요. 이걸 안 쓰면 JPA는 두 쪽을 별개의 관계로 보고 쓸데없는 연결 테이블까지 만들려고 해요.
3. `cascade = CascadeType.ALL`: <strong>cascade(영속성 전이)</strong>는 부모에게 한 일을 자식에게도 똑같이 해 주는 거예요. 도미노처럼요. ALL에는 저장(PERSIST)과 삭제(REMOVE) 등이 모두 들어 있어서, **질문을 삭제하면 달린 답변도 함께 삭제**돼요.
4. `orphanRemoval = true`: 부모와 연결이 끊긴 자식, 즉 **고아 객체를 자동으로 삭제**해요. 예를 들어 `question.getAnswerList().remove(answer)`처럼 **목록에서 빼기만 해도** 그 답변이 DB에서 지워져요. (cascade는 "부모를 지울 때", orphanRemoval은 "목록에서 뺄 때"라고 구분하세요.)
   둘 다 없다면 답변이 FK로 질문을 붙잡고 있어서 질문 삭제가 DB 제약(FK) 에러로 막혀요.
5. `@JoinColumn(name="member_id", nullable = false)`: 작성자 FK 열의 이름을 `member_id`로 정하고, 비어 있으면 안 된다고 지정해요. `Answer.question`처럼 `@JoinColumn`을 안 쓰면 이름이 기본 규칙(필드명_id → `question_id`)으로 정해져요.

![그림 4. cascade + orphanRemoval로 질문 삭제하기](img/04-cascade-delete.svg)

그림에서 **SQL 실행 순서**를 보세요. 답변(자식)이 먼저 지워지고 질문(부모)이 마지막에 지워져요. 순서가 거꾸로면 답변의 FK가 질문을 붙잡고 있어서 에러가 나요.

**`fetch = FetchType.LAZY`는 왜 붙일까요?**
<strong>LAZY(지연 로딩)</strong>는 연관된 객체를 **실제로 사용할 때** DB에서 가져오는 방식이에요.
질문을 조회하면 작성자(`author`)나 답변 목록은 일단 **프록시**로 채워 둬요. 프록시는 진짜 객체인 척하는 **빈 껍데기 대리인**이에요.
그러다 `question.getAuthor().getUsername()`처럼 진짜 값을 꺼내는 순간 그때 SELECT가 나가요.
비유하자면 **택배 송장만 먼저 받고, 상자는 열어 볼 때 가져오는 것**이에요.
반대 개념인 <strong>EAGER(즉시 로딩)</strong>는 질문을 조회할 때 연관 객체까지 한 번에 가져와요. 안 쓰는 데이터까지 매번 끌고 오게 되죠.
참고로 `@ManyToOne`은 기본값이 EAGER라서 교수님이 LAZY를 직접 지정하셨어요. `@OneToMany`는 원래 기본값이 LAZY예요.

![그림 5. LAZY 로딩과 프록시](img/05-lazy-proxy.svg)

그림에서 **SQL이 몇 번 나가는지**를 보세요. `findById`에서 한 번, `getSubject()`에서는 0번, 작성자 이름을 실제로 꺼내는 순간에 한 번 더 나가요. 그 전까지 author 자리에는 빈 껍데기(프록시)만 있어요.

**`@ToString(exclude = "answerList")`는 왜 있을까요?**
Lombok의 `@ToString`은 모든 필드를 문자열로 이어 붙여요.
그런데 Question은 answerList를 출력하고, 각 Answer는 다시 question을 출력하고, 그 question은 또 answerList를 출력하고... 서로를 끝없이 부르게 돼요.
결국 **무한 반복으로 StackOverflowError**가 나요. 그래서 한쪽(answerList)을 출력에서 빼서 고리를 끊은 거예요.

✋ **확인 질문:** Question–Answer 관계에서 연관관계의 주인은 누구이고, 그 이유는 무엇인가요? `mappedBy`는 어느 쪽에 붙나요?
<details><summary>정답 보기</summary>

주인은 `Answer`예요. FK(`question_id`)가 answer 테이블에 있고, 그 FK를 `Answer.question` 필드가 관리하니까요. `mappedBy`는 주인이 **아닌** 쪽, 즉 `Question.answerList`에 붙어요.
</details>

---

## 4. Repository와 쿼리 메서드: 메서드 이름이 곧 SQL

**Repository**는 엔티티를 DB에 저장하고 꺼내는 **창구 직원**이에요.
놀라운 점은 **인터페이스만 만들고 구현 클래스는 안 만든다**는 거예요. 스프링 데이터 JPA가 실행할 때 구현체를 자동으로 만들어서 빈으로 등록해 줘요.

아래 코드는 "Question 엔티티를 다루고, 기본키 타입은 Long인 창구를 만들어 줘. 그리고 이런 조회 기능도 추가해 줘"라는 뜻이에요.

```java
public interface QuestionRepository extends JpaRepository<Question, Long> {
    Question findBySubject(String subject);

    Optional<Question> findBySubjectAndContent(String subject, String content);

    List<Question> findBySubjectLike(String subject);

    Page<Question> findAll(Pageable pageable);
}
```

1. `JpaRepository<Question, Long>`: `<다룰 엔티티, 그 엔티티 @Id의 타입>`이에요. 이걸 상속하기만 해도 `save`, `findAll`, `findById`, `count`, `delete`, `deleteById`가 공짜로 생겨요.
2. `findBySubject`: 이렇게 **메서드 이름 규칙으로 쿼리를 만드는 것**을 **쿼리 메서드**라고 해요. JPA가 이름을 읽고 `where subject = ?`를 만들어요.
3. `findBySubjectAndContent`: `And`로 조건을 이어서 `where subject = ? and content = ?`가 돼요. SQL을 한 줄도 안 썼는데 말이에요.
4. `findBySubjectLike`: `like` 검색이에요. **주의할 점**은 `%`를 **호출하는 쪽이 직접 붙여야** 한다는 거예요. "SBB"가 들어간 제목을 찾으려면 `findBySubjectLike("%SBB%")`로 불러요. `"SBB"`만 넘기면 제목이 정확히 "SBB"인 것만 찾아요. (`findBySubjectContaining`처럼 `Containing`을 쓰면 `%`가 자동으로 붙어요.)
5. `findAll(Pageable)`: Day 1에서 본 페이징이에요.

**`Optional`은 왜 쓸까요?**
`findById(1L)`의 반환 타입은 `Question`이 아니라 <strong>`Optional<Question>`</strong>이에요.
`Optional`은 <strong>"값이 있을 수도, 없을 수도 있는 상자"</strong>예요. 1번 질문이 없을 수도 있잖아요.
그냥 `Question`을 돌려주면 없을 때 `null`이 오고, 그걸 모르고 쓰면 NullPointerException이 터져요.
상자로 주면 꺼내는 쪽이 "없으면 어떻게 할지"를 반드시 정해야 해서 안전해요.

아래는 서비스에서 실제로 상자를 여는 코드예요. 값이 있으면 꺼내고, 없으면 예외를 던져요.

```java
Question question = questionRepository.findById(id)
        .orElseThrow(() -> new EntityNotFoundException("해당 엔티티 없음!"));
```

1. `findById(id)`: `Optional<Question>` 상자를 받아요.
2. `.orElseThrow(...)`: 값이 있으면 꺼내 주고, 없으면 괄호 안의 예외를 던져요.

✋ **확인 질문:** 제목에 "스프링"이 **포함된** 질문을 `findBySubjectLike`로 찾으려면 인자를 어떻게 넘기나요? `findById`의 반환 타입은 무엇인가요?
<details><summary>정답 보기</summary>

`findBySubjectLike("%스프링%")`처럼 `%`를 직접 붙여요. `findById`는 `Optional<Question>`을 반환해요.
</details>

---

## 5. 테스트: `@SpringBootTest`

수업에서 `QuestionRepositoryTest`로 저장, 조회, 수정, 삭제를 확인했죠.
테스트 코드는 <strong>"내 코드가 기대대로 동작하는지 자동으로 확인하는 코드"</strong>예요. 매번 웹 화면을 띄워 눌러 보지 않아도 돼요.

아래 코드는 스프링을 통째로 띄운 뒤 Repository 빈을 받아서, 제목으로 조회한 결과가 1번 질문인지 확인하는 테스트예요.

```java
@SpringBootTest
class QuestionRepositoryTest {

    @Autowired
    private QuestionRepository questionRepository;

    @Test
    void testFindBySubject() {
        Question question = questionRepository.findBySubject("SBB가 뭔가요?");
        assertNotNull(question);
        assertEquals(1, question.getId());
    }
}
```

1. `@SpringBootTest`: 테스트를 실행할 때 **스프링 컨테이너 전체를 실제로 띄워요.** 그래서 빈을 받아 쓸 수 있어요.
2. `@Autowired private QuestionRepository ...`: 컨테이너에 있는 Repository 빈을 주입받아요. 1장에서 배운 DI가 테스트에서도 그대로 쓰여요.
3. `@Test`: "이 메서드는 테스트야"라는 표시예요. JUnit이 실행해요.
4. `assertNotNull(question)`: null이 아니어야 통과해요.
5. `assertEquals(1, question.getId())`: **`assertEquals(기대값, 실제값)`** 순서예요. 다르면 테스트가 실패해요.

**알아 둘 점:** 이 프로젝트는 `application.yml`의 MySQL 설정을 그대로 쓰기 때문에, 테스트가 **실제 DB 데이터**를 건드려요.
그래서 `testFindAll`이 "3개"를 기대하는 것처럼, DB 상태가 바뀌면 테스트 결과도 바뀌어요.
테스트 메서드에 `@Transactional`을 붙이면 테스트가 끝난 뒤 변경을 **롤백(없던 일로)** 해서 DB를 깨끗하게 유지할 수 있어요.

✋ **확인 질문:** `@SpringBootTest`가 없으면 `@Autowired private QuestionRepository questionRepository;`에 값이 들어올까요?
<details><summary>정답 보기</summary>

안 들어와요. 컨테이너가 떠야 빈이 만들어지고 주입되는데, `@SpringBootTest`가 바로 테스트에서 컨테이너를 띄우는 역할을 해요.
</details>

---

## 6. `application.yml`: 프로젝트의 설정판

`application.yml`은 코드를 고치지 않고 **프로그램의 동작을 바꾸는 설정 파일**이에요. 자동차로 치면 운전석의 각종 스위치예요.
아래는 JPA 관련 부분이에요. "테이블은 엔티티에 맞춰 알아서 고치고, 실행되는 SQL은 콘솔에 예쁘게 보여 줘"라는 설정이에요.
실제 파일에서는 이 부분이 `spring:` 아래에 들어 있어서, 점으로 이은 전체 이름은 `spring.jpa.hibernate.ddl-auto`, `spring.jpa.show-sql`이에요.

```yaml
jpa:
  open-in-view: true      # JPA 영속성 컨텍스트를 뷰까지 유지할지 여부
  hibernate:
    ddl-auto: update      # create, update, ...
    naming:
      physical-strategy: org.hibernate.boot.model.naming.CamelCaseToUnderscoresNamingStrategy
  show-sql: true          # SQL 출력 여부
  properties:
    hibernate:
      format_sql: true    # SQL 포맷팅 여부
```

1. `ddl-auto: update`: 앱이 시작할 때 **엔티티와 테이블을 비교해서 바뀐 부분을 반영**해요. 새 필드가 생기면 열을 추가하고, **기존 데이터는 그대로** 둬요. 다른 값들도 객관식 보기로 자주 나와요.
   - `create`: 시작할 때마다 테이블을 **지우고 새로** 만들어요. 데이터가 날아가요.
   - `create-drop`: create와 같고, 끝날 때 테이블도 지워요.
   - `validate`: 고치지는 않고, 엔티티와 테이블이 **다르면 에러만** 내요.
   - `none`: 아무것도 안 해요.
2. `naming.physical-strategy: CamelCaseToUnderscoresNamingStrategy`: 자바의 카멜 표기를 DB의 밑줄 표기로 바꿔요. 예를 들어 `createdBy` 필드는 `created_by` 열이 돼요.
3. `show-sql: true`: 실행되는 SQL을 **콘솔에 출력**해요. Day 1에서 페이징 SQL 2개를 눈으로 본 것도 이 설정 덕분이에요.
4. `format_sql: true`: 그 SQL을 줄바꿈해서 **보기 좋게** 출력해요.
5. `open-in-view: true`: 화면(Thymeleaf)을 다 그릴 때까지 DB 연결 상태(영속성 컨텍스트)를 유지해요. 그래서 템플릿에서 `question.answerList`나 `question.author.username`처럼 **LAZY 객체를 꺼내도** 조회가 돼요. 이게 꺼져 있으면 화면에서 LAZY 객체를 꺼낼 때 이미 연결이 닫혀 에러가 날 수 있어요.

그 밖에 `thymeleaf.cache: false`와 `devtools`는 템플릿을 고치면 서버를 재시작하지 않아도 바로 반영되게 해 주는 개발 편의 설정이에요.

✋ **확인 질문:** 수업 중에 엔티티에 필드를 하나 추가했는데, 이미 저장한 질문 데이터는 지우고 싶지 않아요. `ddl-auto`를 `create`와 `update` 중 무엇으로 둬야 할까요?
<details><summary>정답 보기</summary>

`update`예요. `create`는 시작할 때마다 테이블을 지우고 새로 만들어서 데이터가 사라져요.
</details>

---

## 7. 컨트롤러: 요청을 받고 무엇을 돌려주나

브라우저의 요청을 제일 먼저 받는 게 컨트롤러예요.
여기서는 시험에 잘 나오는 세 가지를 볼게요. **무엇을 돌려주는지**, **이동은 어떻게 시키는지**, **주소의 값은 어떻게 받는지**예요.

### 7-1. `@Controller`는 화면 이름을, `@RestController`는 데이터를 돌려준다

아래는 질문 목록 컨트롤러예요. 데이터를 Model에 담고 **"question/list 화면을 그려 줘"라고 화면 이름을 돌려주는** 코드예요.

```java
@Controller
@RequestMapping("/question")
public class QuestionController {
    @GetMapping("/list")
    public String list(Model model,
                       @RequestParam(value = "page", defaultValue="0") int page) {
        Page<Question> paging = questionService.getList(page);
        model.addAttribute("paging", paging);
        return "question/list";
    }
}
```

1. `@RequestMapping("/question")`: 이 컨트롤러의 모든 주소 앞에 `/question`이 붙어요. 그래서 `@GetMapping("/list")`는 실제로 `/question/list`예요.
2. `return "question/list"`: 이 문자열은 **글자 그대로 응답되는 게 아니라 화면(뷰) 이름**이에요. Thymeleaf가 `templates/` + `question/list` + `.html`, 즉 <strong>`templates/question/list.html`</strong>을 찾아 HTML로 그려서 보내요. (`static/` 폴더는 CSS·JS처럼 Thymeleaf를 거치지 않고 **그대로** 보내는 파일을 두는 곳이라 뷰 이름과는 상관없어요.)

반대로 아래 코드는 화면 없이 **데이터(객체)를 그대로** 돌려줘요.

```java
@RestController
public class DataController {
    @GetMapping("/data")
    public Point data() {
        Point p = new Point(10, 20);
        return p;
    }
}
```

1. `@RestController`는 <strong>`@Controller` + `@ResponseBody`</strong>예요.
2. `@ResponseBody`가 붙으면 반환값을 화면 이름으로 해석하지 않아요. **객체를 JSON으로 바꿔서 응답 본문에 그대로** 담아요. JSON은 `{"x":10.0,"y":20.0}`처럼 데이터를 주고받는 텍스트 형식이에요. (`Point`의 `getX()`가 double을 돌려줘서 `10.0`으로 찍혀요.)
3. 그래서 `/data`에 접속하면 HTML 화면이 아니라 데이터 글자가 보여요. 앱이나 프런트엔드에 데이터만 줄 때(REST API) 써요.

비유하자면 `@Controller`는 **요리를 접시에 예쁘게 담아 내는 식당**이고, `@RestController`는 **재료만 포장해 주는 가게**예요.

### 7-2. `redirect:`는 브라우저에게 "다시 요청해"라고 시킨다

질문을 등록하는 코드의 마지막 줄을 보세요. 저장이 끝나면 목록 화면을 그리는 대신 **목록 주소로 다시 가라고 지시**해요.

```java
@PostMapping("/create")
public String createQeustion(@Valid QuestionDto questionDto, BindingResult bindingResult, Principal principal){
    ...
    questionService.createQuestion(questionDto, author);
    return "redirect:/question/list";
}
```

1. `"redirect:"`로 시작하면 뷰 이름이 아니에요. 스프링은 브라우저에게 <strong>"`/question/list`로 새로 GET 요청을 보내"</strong>라는 응답(**302 리다이렉트**)을 보내요.
2. 브라우저는 그 말을 듣고 스스로 `/question/list`를 다시 요청해요. 그래서 **주소창도 `/question/list`로 바뀌어요.**

**리다이렉트**는 비유하자면 창구 직원이 "그 업무는 3번 창구로 가세요"라고 **안내만 하고, 내가 직접 3번 창구로 다시 가는 것**이에요.

**왜 저장 후에 굳이 리다이렉트할까요?**
리다이렉트 없이 바로 화면을 그리면 주소창에 POST 요청이 남아요. 그 상태에서 새로고침(F5)하면 **질문이 또 등록돼요.**
리다이렉트하면 마지막 요청이 GET이라 새로고침해도 목록만 다시 보여요.
이 패턴을 <strong>PRG(Post → Redirect → Get)</strong>라고 해요.

![그림 6. 화면 이름 반환 vs redirect](img/06-view-vs-redirect.svg)

그림에서 B의 **③ 302 응답** 상자를 보세요. 서버는 화면을 주지 않고 "이 주소로 다시 가"라고만 해요. 그래서 브라우저가 ④에서 GET을 한 번 더 보내고, 마지막 요청이 GET이라 F5를 눌러도 안전해요.

### 7-3. 주소의 값 받기: `@PathVariable` vs `@RequestParam`

주소로 값을 넘기는 방법은 두 가지예요.
하나는 `/question/3`처럼 **경로 자체에 값을 넣는 것**이고, 다른 하나는 `/question/list?page=2`처럼 **`?` 뒤에 이름=값으로 붙이는 것**이에요.
뒤의 `?page=2` 부분을 **쿼리스트링**이라고 해요. 택배 주소 뒤에 붙는 "부재 시 경비실" 같은 추가 메모라고 생각하면 돼요.

아래는 상세 화면 코드예요. 경로의 `{id}` 자리에 들어온 값을 꺼내 쓰는 코드예요.

```java
@GetMapping("/{id}")
public String detail(@PathVariable("id") Long id, AnswerDto answerDto, Model model) {
    Question question = questionService.getQuestion(id);
    model.addAttribute("question", question);
    return "question/detail";
}
```

1. `@GetMapping("/{id}")`: `{id}`는 빈칸이에요. `/question/3`이면 `3`이 들어가요.
2. `@PathVariable("id") Long id`: 그 **경로의 빈칸 값**을 꺼내요.
3. 반면 7-1의 `@RequestParam(value = "page", defaultValue="0")`는 **쿼리스트링 `?page=2`의 값**을 꺼내요.

정리하면, 경로 안의 값은 `@PathVariable`, `?` 뒤의 값은 `@RequestParam`이에요.

✋ **확인 질문:** `/question/7`에서 7을 받을 때와 `/question/list?page=3`에서 3을 받을 때 각각 어떤 어노테이션을 쓰나요? 그리고 `return "redirect:/question/list"`와 `return "question/list"`의 차이는 무엇인가요?
<details><summary>정답 보기</summary>

7은 `@PathVariable`, 3은 `@RequestParam`으로 받아요. `"question/list"`는 서버가 `templates/question/list.html`을 바로 그려서 보내요. `"redirect:/question/list"`는 브라우저에게 그 주소로 새 GET 요청을 보내라고 지시해요(302). 그래서 주소창이 바뀌고, 새로고침해도 중복 등록이 안 돼요.
</details>

---

## 8. Thymeleaf: 레이아웃과 폼

### 8-1. 공통 틀 레이아웃: `layout:decorate`, `layout:fragment`

모든 페이지에 헤더, 부트스트랩 CSS, 푸터를 일일이 복사해 넣으면, 헤더를 고칠 때 모든 파일을 고쳐야 해요.
그래서 **공통 틀(layout.html)을 하나 만들고, 각 페이지는 본문만** 써요.
비유하자면 **액자 틀은 하나고, 그림만 갈아 끼우는 것**이에요.

먼저 액자 틀인 `layouts/layout.html`이에요. 공통 부분을 두고, 페이지마다 다른 내용이 들어갈 **빈자리에 이름표**를 붙여 둔 코드예요.

```html
<header th:replace="~{fragments/header::header}"></header>

<main class="flex-grow-1" layout:fragment="content">
    <!-- 각 화면 뷰 템플릿의 본문이 이 자리에 삽입됩니다. -->
</main>

<footer th:replace="~{fragments/footer::footer}"></footer>

<th:block layout:fragment="script"></th:block>
```

1. `layout:fragment="content"`: <strong>"content라는 이름의 빈자리"</strong>예요. 각 페이지의 본문이 여기 들어와요.
2. `layout:fragment="script"`: 페이지마다 다른 자바스크립트가 들어올 빈자리예요.
3. `th:replace="~{fragments/header::header}"`: **`fragments/header.html` 파일 안에서 `th:fragment="header"`로 이름 붙인 부분**을 가져와 이 `<header>` 태그를 **통째로 교체**해요. `~{파일경로::조각이름}` 형식이에요.

그 헤더 조각은 이렇게 이름표가 붙어 있어요.

```html
<div th:fragment="header">
    <nav class="navbar ...">...</nav>
</div>
```

1. `th:fragment="header"`: "이 부분을 `header`라는 이름의 조각으로 쓸 수 있게 해 줘"라는 표시예요. 정의는 `th:fragment`로, 가져다 쓰기는 `th:replace`로 해요.

이제 그림 쪽인 `question/list.html`이에요. "나는 layout 틀을 쓸 거고, 내 본문은 content 자리에 넣어 줘"라는 코드예요.

```html
<html xmlns:th="http://www.thymeleaf.org"
      xmlns:layout="http://www.ultraq.net.nz/thymeleaf/layout"
      layout:decorate="~{layouts/layout}">

<div layout:fragment="content" class="container my-3">
    <h2 class="mb-4">질문 리스트</h2>
    ...
</div>
```

1. `layout:decorate="~{layouts/layout}"`: <strong>"`layouts/layout.html`을 틀로 써서 나를 꾸며 줘"</strong>라는 뜻이에요.
2. `layout:fragment="content"`: 이 `<div>`가 틀의 **content 빈자리에 끼워질** 내용이에요. 이름이 틀과 같아야 맞물려요.
3. 결과적으로 브라우저에는 "공통 헤더 + 질문 리스트 본문 + 공통 푸터"가 합쳐진 한 페이지가 가요.

![그림 7. Thymeleaf 레이아웃 조립](img/07-thymeleaf-layout.svg)

그림에서 가운데 주황 틀의 **점선 칸**을 보세요. list.html은 이 빈자리만 채우고, 헤더와 푸터는 `th:replace`가 조각 파일에서 가져와 끼워요. 오른쪽이 그렇게 조립된 결과예요.

### 8-2. 폼과 DTO 연결: `th:object`, `th:field`

회원가입 폼은 입력칸이 `MemberDto`의 필드와 짝지어져 있어요.
아래 코드는 <strong>"이 폼은 memberDto 객체를 위한 거고, 이 입력칸은 그 객체의 username 필드야"</strong>라고 연결하는 코드예요.

```html
<form th:action="@{/member/signup}" th:object="${memberDto}" method="post">
    <input type="text" th:field="*{username}" id="username" class="form-control">
    <p th:if="${#fields.hasErrors('username')}" th:errors="*{username}" class="fieldError"></p>
</form>
```

1. `th:object="${memberDto}"`: 이 폼이 다룰 객체를 정해요. 그래서 GET 컨트롤러가 `signup(MemberDto memberDto)`처럼 매개변수로 받아 둬요. 이렇게 받기만 해도 스프링이 모델에 `memberDto`라는 이름으로 **자동으로** 담아 줘요 (클래스명 첫 글자 소문자, 빈 이름 규칙과 같아요).
2. `th:field="*{username}"`: `*{...}`는 <strong>"위에서 정한 객체(memberDto)의 필드"</strong>를 가리켜요. `th:field`는 input에 `id="username"`, `name="username"`, `value="(현재 값)"`을 **자동으로** 만들어요.
   - `name`이 DTO 필드명과 같아야 제출할 때 값이 DTO에 들어가요.
   - `value`가 채워져서, 검증에 실패해 다시 돌아와도 **입력한 값이 남아 있어요.**
3. `#fields.hasErrors('username')`: username에 검증 에러가 있으면 true예요.
4. `th:errors="*{username}"`: 그 에러 메시지(예: "사용자ID는 3~30자로 입력하세요.")를 출력해요.

**왜 `th:field`를 쓸까요?** `name`이나 `value`를 손으로 쓰면 오타 하나에 값이 DTO로 안 들어가고, 에러로 돌아왔을 때 입력값도 사라져요. `th:field`는 이걸 자동으로 맞춰 줘요.

마지막으로 자주 보이는 두 표현도 짚고 갈게요.
- `th:href="@{|/question/${question.id}|}"`: `@{...}`는 URL을 만드는 식이고, `|...|`는 그 안에서 `${}` 값을 문자열에 끼워 넣는 **리터럴 치환**이에요. 결과는 `/question/3` 같은 주소예요.
- `#temporals.format(question.created, 'yyyy-MM-dd HH:mm')`: 날짜를 원하는 모양의 글자로 바꿔요.

✋ **확인 질문:** `layout:decorate`, `layout:fragment`, `th:fragment`, `th:replace` 중에서 ① 내 페이지가 공통 틀을 쓰겠다고 선언하는 것, ② 다른 파일의 조각을 가져와 태그를 교체하는 것은 각각 무엇인가요?
<details><summary>정답 보기</summary>

① `layout:decorate="~{layouts/layout}"`예요 (본문은 `layout:fragment="content"`로 틀의 빈자리에 맞춰 넣어요). ② `th:replace="~{fragments/header::header}"`예요 (가져올 조각은 상대 파일에서 `th:fragment="header"`로 정의해요).
</details>

---

## 9. 페이징·시큐리티 문항 (모의고사 18번, 27~30번)

모의고사 18번과 27~30번은 Day 1~3에서 배운 내용이에요. 헷갈리면 아래 요약을 다시 보세요.
- 18번 `Page`로 받으면 SQL 2번(`limit` + `count`), 27번 `PageRequest`, 최신순 정렬 → [Day 1 페이징](../day01-paging/LESSON.md)의 "시험 직전 요약"
- 28번 CSRF 토큰 → [Day 2 시큐리티 설정](../day02-security-config/LESSON.md)의 CSRF 부분
- 29번 로그인 처리 순서, 30번 `Principal`로 작성자 저장 → [Day 3 로그인 흐름](../day03-security-login/LESSON.md)의 1장과 4장

---

## 10. 시험 직전 요약

> **한 줄 핵심:** 객체는 스프링이 만들고 넣어 주고(IoC/DI), 테이블은 엔티티로 다루고(JPA), 화면은 Thymeleaf 틀에 조각을 끼워 만든다.

#### ① DI 3단계

| 단계 | 누가 new 하나? | 키워드 |
|---|---|---|
| basic | 판매상(OrderManager)이 직접 new KiaMaker() | **강한 결합** (바꾸려면 판매상 코드 수정) |
| interfaces | main이 만들어 생성자/세터로 넣어 줌 (CarMaker 인터페이스) | **DI** (의존성 주입) |
| annotation | 스프링 컨테이너 (@Component, @Service, @Autowired + component-scan) | **IoC** (제어의 역전) |

| 무엇 | 답 |
|---|---|
| @Autowired가 찾는 기준 | **타입** → 여러 개면 변수 이름 → 그래도 모르면 @Qualifier("이름") / @Named |
| 못 고르면 | NoUniqueBeanDefinitionException |
| 기본 빈 이름 | 클래스명 첫 글자 소문자 (OrderManager → orderManager) |
| @RequiredArgsConstructor + private final | 생성자 주입 (권장) |

#### ② JPA 엔티티와 Lombok

| 어노테이션 | 뜻 |
|---|---|
| @Entity | 테이블과 연결되는 클래스 |
| @Id + @GeneratedValue(IDENTITY) | 기본키, DB auto_increment |
| @Column(length=100, nullable=false) | 길이 100, 필수 |
| columnDefinition="TEXT" | 긴 글 |
| @ToString(exclude="answerList") | 양방향 무한 호출(StackOverflowError) 방지 |
| @Getter / @Setter | getter / setter 자동 생성 |
| @NoArgsConstructor | 기본 생성자 (JPA에 필요) |
| @Builder | builder()...build() 로 객체 생성 |
| @Data | DTO용 묶음 |

#### ③ 연관관계

| 무엇 | 답 |
|---|---|
| FK(question_id)가 있는 테이블 | answer |
| 연관관계의 주인 | Answer.question (@ManyToOne) |
| mappedBy를 쓰는 쪽 | 주인이 **아닌** 쪽 = Question.answerList |
| cascade = ALL | 질문을 삭제하면 답변도 삭제 (REMOVE 포함) |
| orphanRemoval = true | answerList에서 **뺀** 답변도 삭제 |
| LAZY | 실제로 쓸 때 조회 (그 전엔 프록시) |
| @ManyToOne의 기본 fetch | EAGER (그래서 LAZY를 직접 지정) |

#### ④ Repository

| 무엇 | 답 |
|---|---|
| JpaRepository<엔티티, PK타입> | save · findAll · findById · count · delete 기본 제공 |
| findBySubjectAndContent | where subject=? and content=? |
| "SBB"가 **포함된** 제목 찾기 | findBySubjectLike("%SBB%") (% 를 직접) |
| findById의 반환 | Optional → .orElseThrow(...) |

#### ⑤ 테스트와 설정

| 무엇 | 답 |
|---|---|
| @SpringBootTest | 컨테이너를 띄우고 @Autowired로 빈을 받아 테스트 |
| assertEquals(기대값, 실제값) | 순서 주의 |
| ddl-auto: create | 지우고 새로 생성 |
| ddl-auto: update | 바뀐 것만 반영, 데이터 유지 |
| ddl-auto: validate / none | 검사만 / 아무것도 안 함 |
| show-sql / format_sql | SQL 출력 / 보기 좋게 줄바꿈 |
| open-in-view | 화면에서도 LAZY 조회 가능 |

#### ⑥ 컨트롤러와 Thymeleaf

| 코드 | 결과 |
|---|---|
| @Controller + return "question/list" | templates/question/list.html 렌더링 |
| @RestController | @Controller + @ResponseBody → 객체를 **JSON**으로 |
| return "redirect:/question/list" | 302 → 브라우저가 새 GET 요청 (PRG, 새로고침 중복 방지) |
| /question/detail/**3** 의 3 | @PathVariable |
| ?page=**2** 의 2 | @RequestParam |
| layout:decorate / layout:fragment | 틀 사용 선언 / 빈자리에 끼울 내용 |
| th:fragment / th:replace="~{파일::조각}" | 조각 정의 / 조각으로 교체 |
| th:object + th:field | id · name · value 자동 생성 |
| #fields.hasErrors / th:errors | 에러가 있는지 / 에러 메시지 출력 |

#### ⑦ 자주 나오는 함정

| ❌ 틀린 생각 | ✅ 맞는 답 |
|---|---|
| mappedBy를 쓴 쪽이 주인 | FK를 가진 쪽(Answer)이 주인 |
| findBySubjectLike("SBB")로 포함 검색 | "%SBB%" |
| 질문 삭제 때 답변을 지우는 건 orphanRemoval | 삭제 전파는 **cascade** |
| redirect = 서버 내부에서 이동 | 브라우저가 새 요청 (302) |
| @ManyToOne 기본은 LAZY | 기본은 **EAGER** |
| 같은 타입 빈이 2개면 아무거나 주입 | 이름으로도 못 고르면 에러 |

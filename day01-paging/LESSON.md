# Day 1 — 페이징: 질문 목록을 10개씩 나눠 보여 주기

> **오늘의 목표**
> "`/question/list?page=2` 주소로 들어갔을 때, 화면에 질문 10개와 페이지 버튼이 나오기까지 어떤 코드가 어떤 순서로 실행되고, 데이터가 어떤 모양으로 바뀌는지"를 내 말로 설명할 수 있게 되는 것이에요.
>
> **읽는 법**
> 위에서부터 천천히 읽으세요. 코드가 나오면 바로 아래 해설을 같이 읽고, 섹션 끝의 ✋ 확인 질문은 꼭 스스로 답해 본 뒤에 정답을 펼쳐 보세요.
> 교재 코드는 `SBB_2026`(교수님 최신 코드)이고, 페이징 부분은 내 `Spring_A`와 완전히 같아요.

---

## 1. 페이징이 뭐고, 왜 필요할까요?

네이버에서 검색하면 결과가 수만 개여도 한 화면에 10개 정도만 나오고, 아래에 `1 2 3 4 5 … 다음` 버튼이 있죠. 이렇게 **많은 데이터를 일정 개수씩 잘라서 한 페이지씩 보여 주는 것**을 <strong>페이징(paging)</strong>이라고 해요.

페이징이 없다고 생각해 볼게요. 질문이 300개 있을 때 `findAll()`로 목록을 만들면 이런 일이 생겨요.

1. DB에서 300개를 **전부** 꺼내요.
2. 자바 메모리에 300개 객체를 **전부** 만들어요.
3. 브라우저에 300줄짜리 표를 **전부** 그려요.

300개 정도면 버틸 수 있지만, 실제 서비스처럼 3만 개, 300만 개가 되면 서버도 느려지고 화면도 끝없이 길어져요. 그래서 이렇게 하자는 거예요.

> **"DB에서 처음부터 지금 화면에 필요한 10개만 꺼내자. 그리고 페이지 버튼을 그리기 위해 전체가 몇 개인지만 따로 세자."**

이것이 페이징의 핵심 아이디어예요. 오늘 배우는 코드는 전부 이 한 문장을 구현하는 코드입니다.

<details><summary>✋ 확인 질문: 페이징을 하면 DB에서 몇 개를 꺼내나요?</summary>

전체를 꺼내지 않고 **현재 페이지에 필요한 개수(여기서는 10개)만** 꺼내요. 대신 페이지 버튼을 그리려면 전체 개수가 필요해서, 개수만 따로 한 번 더 세요.
</details>

---

## 2. 먼저 등장인물을 알아 둬요

흐름을 따라가기 전에, 이 흐름에 나오는 역할들을 **식당**에 비유해서 소개할게요. 이름만 알면 흐름이 훨씬 잘 읽혀요.

| 역할 | 교재 코드 | 식당 비유 | 하는 일 |
|---|---|---|---|
| 브라우저 | 크롬 등 | 손님 | 주소(URL)로 "이거 보여 주세요" 하고 요청해요 |
| **Controller** | `QuestionController` | 홀 직원 | 손님의 주문(요청)을 받고, 주방에 전달하고, 완성된 음식을 손님에게 내가요 |
| **Service** | `QuestionService` | 주방장 | 실제 일(비즈니스 로직)을 해요. 여기서는 "몇 페이지를 몇 개씩, 어떤 순서로"를 정해요 |
| **Repository** | `QuestionRepository` | 창고 관리인 | DB(창고)에서 데이터를 꺼내거나 넣어요. SQL을 대신 만들어 줘요 |
| **DB** | MySQL | 창고 | 질문 데이터가 실제로 저장된 곳이에요 |
| **Model** | `Model model` | 쟁반 | 컨트롤러가 화면에 보낼 데이터를 담는 그릇이에요 |
| **Thymeleaf** | `question/list.html` | 플레이팅 | 쟁반에 담긴 데이터를 꺼내 HTML 화면으로 예쁘게 담아요 |

요청은 **손님 → 홀 직원 → 주방장 → 창고 관리인 → 창고** 순서로 들어가요. 결과는 반대로 **창고 → 창고 관리인 → 주방장 → 홀 직원 → 쟁반 → 플레이팅 → 손님** 순서로 나와요. 이 왕복이 오늘 흐름의 뼈대예요.

---

## 3. 흐름을 7단계로 따라가기

이제 실제로 `/question/list?page=2`라는 요청이 처리되는 과정을 한 단계씩 따라가 볼게요. 각 단계마다 **무엇이 들어오고, 누가 무엇을 하고, 무엇을 다음 단계로 넘기는지**를 꼭 확인하세요.

예시는 **질문이 전부 305개** 있다고 가정할게요.

먼저 전체 지도를 한 장으로 보고 시작해요. 아래 단계를 읽다가 길을 잃으면 이 그림으로 돌아오세요.

![그림 1. 요청이 화면이 되기까지](img/01-flow.svg)

왼쪽 파란 칸(①~④)은 요청이 **들어가는 길**이고, 오른쪽 초록 칸(⑤~⑦)은 결과가 **나오는 길**이에요. 각 칸의 초록 글씨를 따라 읽으면, 데이터가 `"2"`(글자) → `2`(숫자) → 주문서 → SQL → Page 상자 → HTML로 **모양이 바뀌는 과정**이 보여요.

### 1단계. 브라우저가 주소로 요청을 보내요

사용자가 주소창에 이렇게 입력했거나, 페이지 버튼을 눌러서 이 주소로 이동했다고 해 볼게요.

```
http://localhost:8080/question/list?page=2
```

이 주소는 세 부분으로 나눠 읽어요.

1. `http://localhost:8080`: 내 컴퓨터에서 8080번 포트로 실행 중인 스프링 서버예요.
2. `/question/list`: <strong>경로(path)</strong>예요. "질문 목록 페이지를 주세요"라는 뜻이에요.
3. `?page=2`: <strong>쿼리스트링(query string)</strong>이에요. `?` 뒤에 `이름=값` 형태로 추가 정보를 붙이는 거예요. 여기서는 "그중에서 page가 2인 것"이라는 뜻이에요.

여기서 중요한 점이 하나 있어요. **주소에 들어 있는 값은 전부 글자(문자열)예요.** 지금 `page=2`의 `2`도 숫자 2가 아니라 글자 `"2"`예요. 이 글자를 숫자로 바꾸는 일은 다음 단계에서 스프링이 해 줘요.

➡️ **넘기는 것:** `GET /question/list`라는 요청과, 그 안에 든 문자열 `page="2"`

### 2단계. 컨트롤러가 요청을 받아요 (홀 직원)

스프링은 들어온 주소를 보고 "이 주소를 담당하는 메서드가 누구지?"를 찾아요. `/question/list`를 담당하는 메서드는 이거예요.

```java
@Controller
@RequestMapping("/question")
public class QuestionController {

    @GetMapping("/list")
    public String list(Model model,
                       @RequestParam(value = "page", defaultValue = "0") int page) {
        Page<Question> paging = questionService.getList(page);
        model.addAttribute("paging", paging);
        return "question/list";
    }
}
```

위에서부터 한 줄씩 볼게요.

1. `@RequestMapping("/question")`: 이 클래스의 모든 주소 앞에 `/question`이 붙는다는 뜻이에요.
2. `@GetMapping("/list")`: 그래서 이 메서드는 **GET `/question/list`** 요청을 담당해요. (GET은 "조회해 주세요"라는 요청 방식이에요.)
3. `@RequestParam(value = "page", ...) int page`: 쿼리스트링에서 이름이 `page`인 값을 꺼내 `page` 변수에 넣어 달라는 뜻이에요.
   - 이때 스프링이 글자 `"2"`를 숫자 `2`로 **자동 변환**해 줘요. 변수 타입이 `int`이기 때문이에요.
   - 만약 `?page=abc`처럼 숫자로 바꿀 수 없는 값이 오면 변환에 실패해서 **400 Bad Request**(잘못된 요청) 에러가 나요.
4. `defaultValue = "0"`: `?page=...`가 **아예 없을 때** 쓸 기본값이에요.
   - 메뉴의 "질문 목록" 링크는 그냥 `/question/list`예요. page가 없으니 기본값 0이 들어가서 첫 페이지가 나와요.
   - 만약 `defaultValue`를 지우면? `@RequestParam`은 기본적으로 <strong>"이 값은 꼭 있어야 해"(required=true)</strong>라서, page 없이 들어오면 **400 에러**가 나요.
5. `questionService.getList(page)`: 홀 직원이 주방장에게 "2페이지 목록 만들어 주세요" 하고 주문을 넘겨요. 결과로 `Page<Question>`을 받아요. (4단계에서 자세히)
6. `model.addAttribute("paging", paging)`: 받은 결과를 쟁반(Model)에 `"paging"`이라는 이름표를 붙여서 담아요. (6단계에서 자세히)
7. `return "question/list"`: 어떤 화면 파일로 그릴지 알려 줘요. (6단계에서 자세히)

➡️ **넘기는 것:** 숫자 `2` → `QuestionService.getList(2)`

### 3단계. 서비스가 "주문서(Pageable)"를 만들어요 (주방장)

주방장은 창고 관리인에게 무작정 "질문 주세요" 하지 않고, <strong>"몇 번째 페이지를, 몇 개씩, 어떤 순서로"</strong>를 적은 **주문서**를 만들어서 건네요. 이 주문서가 `Pageable`이에요.

```java
public Page<Question> getList(int page) {
    Pageable pageable = PageRequest.of(page, 10, Sort.by(Sort.Order.desc("created")));
    Page<Question> paging = questionRepository.findAll(pageable);
    return paging;
}
```

1. `Pageable`: "페이지 요청 정보"를 담는 <strong>인터페이스(약속된 모양)</strong>예요. 페이지 번호, 페이지 크기, 정렬 정보를 가지고 있어요.
2. `PageRequest.of(page, 10, ...)`: `Pageable`을 실제로 만들어 주는 메서드예요. 괄호 안의 세 값은 각각 이런 뜻이에요.
   - 첫 번째 `page`(=2): 몇 번째 페이지인지. ⚠️ **0부터 시작해요.** 화면에서 사람이 보는 "1페이지"가 page=0, "3페이지"가 page=2예요. 시험에 자주 나와요.
   - 두 번째 `10`: 한 페이지에 몇 개씩 보여 줄지 (**페이지 크기, size**)
   - 세 번째 `Sort...`: 어떤 순서로 정렬할지
3. `Sort.by(Sort.Order.desc("created"))`: `created`(작성일시) 기준 <strong>내림차순(desc)</strong>이에요. 최근 날짜가 위로 오니까 **최신 글이 맨 위**에 와요. 오름차순은 `asc`예요.
   - 여기서 `"created"`는 DB의 컬럼 이름이 아니라 **자바 엔티티의 필드 이름**이에요. `Question`이 상속하는 `BaseEntity`의 부모 클래스 `BaseTimeEntity`에 `private LocalDateTime created;`라는 필드가 있어요. JPA는 필드 이름을 보고 알아서 SQL로 바꿔 줘요.
   - 참고로 교재에 주석 처리된 `PageRequest.of(page, 10, Sort.Direction.DESC, "created")`도 완전히 같은 뜻이에요. 표현만 다를 뿐이에요.
4. `questionRepository.findAll(pageable)`: 주문서를 창고 관리인에게 건네요.

➡️ **넘기는 것:** 주문서 `Pageable { page=2, size=10, sort=created 내림차순 }` → `QuestionRepository`

### 4단계. 리포지토리가 DB에 SQL을 보내요 (창고 관리인)

```java
public interface QuestionRepository extends JpaRepository<Question, Long> {
    Page<Question> findAll(Pageable pageable);
}
```

이 코드를 보면 이상한 점이 있어요. **`interface`라서 메서드 내용(구현)이 하나도 없어요.** 그런데 어떻게 동작할까요?

1. `extends JpaRepository<Question, Long>`: "나는 `Question` 엔티티를 다루고, 기본키(id) 타입은 `Long`이야"라고 선언한 거예요.
2. 스프링 데이터 JPA는 프로그램이 시작될 때 이 인터페이스를 보고 **구현 클래스를 자동으로 만들어 줘요.** 그래서 우리는 인터페이스만 써도 돼요.
3. `Page<Question> findAll(Pageable pageable);`: 사실 이 줄은 **지워도 동작해요.** `JpaRepository`가 이미 `findAll(Pageable)`을 가지고 있기 때문이에요(상위 인터페이스인 `PagingAndSortingRepository`로부터 물려받음). 교수님이 수업에서 눈에 보이게 하려고 적어 둔 거예요.

`findAll(pageable)`이 호출되면 JPA는 주문서를 보고 **SQL을 2번** 실행해요. (`application.yml`에 `show-sql: true`가 켜져 있어서, 앱을 실행하면 콘솔에서 실제로 볼 수 있어요. 단, 콘솔에는 숫자 대신 `?`가 찍히고 `limit ?, ?`처럼 모양이 조금 다를 수 있어요. 뜻은 아래와 같아요.)

**첫 번째 SQL: 이번 페이지 내용 가져오기**
```sql
select ... from question order by created desc limit 10 offset 20
```
- `order by created desc`: 최신순으로 줄을 세워요.
- `offset 20`: **앞에서 20개는 건너뛰어요.** 왜 20일까요? page=0이 1~10번째, page=1이 11~20번째, page=2가 21~30번째 글이니까 앞의 20개를 건너뛰어야 해요. 그래서 **offset = page × size = 2 × 10 = 20**이에요.
- `limit 10`: 거기서부터 **10개만** 가져와요.

![그림 2. offset과 limit](img/02-offset.svg)

회색 칸(page 0, 1)이 offset으로 **건너뛰는 20개**, 초록 칸(page 2)이 limit으로 **실제로 가져오는 10개**예요. 맨 오른쪽 page 30에 글이 5개뿐인 것도 보세요. 이 때문에 totalPages가 30이 아니라 31이에요.

**두 번째 SQL: 전체 개수 세기**
```sql
select count(*) from question
```
- 페이지 버튼을 그리려면 "전체가 몇 페이지인지"를 알아야 해요. 그래서 전체 개수(305)를 따로 세요.
- 반환 타입이 `Page`라서 이 count 쿼리가 실행돼요. 반환 타입이 그냥 `List`면 count 없이 1번만 실행돼요.
- (참고) 실제 콘솔에는 이 2개 **뒤에도** `select ... from answer`, `select ... from member` 같은 SQL이 줄줄이 더 찍혀요. 목록 화면(`list.html`)이 글마다 답변 수(`question.answerList`)와 작성자(`question.author`)를 꺼낼 때, 그 순간에 추가로 조회하기 때문이에요(LAZY 로딩, Day 4 그림 5). 페이징이 실행하는 SQL은 여전히 2번이에요.
- (참고) 마지막 페이지처럼 가져온 글이 10개보다 적으면 JPA가 전체 개수를 계산으로 알 수 있어서 count를 생략하기도 해요. 시험에서 "Page로 받으면 SQL 몇 번?"이라고 물으면 답은 **2번**이에요.

➡️ **넘기는 것:** DB에서 받은 질문 10줄 + 전체 개수 305 → JPA가 이것을 `Page<Question>` 객체 하나로 포장

### 5단계. 결과 상자 `Page<Question>`을 열어 봐요

`Page`는 **"이번 페이지 데이터 + 페이지 정보"를 함께 담은 상자**예요. 우리 예시(305개, page=2)에서 이 상자 안에는 이런 값들이 들어 있어요.

| 꺼내는 메서드 | 값 | 뜻 |
|---|---|---|
| `getContent()` | 질문 10개 리스트 | 이번 페이지에 보여 줄 질문들 |
| `getNumber()` | 2 | 현재 페이지 번호 (0부터) |
| `getSize()` | 10 | 페이지 크기 |
| `getTotalElements()` | 305 | 전체 글 개수 (두 번째 SQL 결과) |
| `getTotalPages()` | 31 | 전체 페이지 수. 305 ÷ 10 = 30.5이고, 남는 5개도 한 페이지가 필요하니 **올림해서 31** |
| `hasPrevious()` | true | 이전 페이지가 있는지 (page가 0이면 false) |
| `hasNext()` | true | 다음 페이지가 있는지 (마지막 페이지면 false) |
| `isEmpty()` | false | 내용이 비었는지 |

이 표가 중요한 이유는, **6~7단계에서 화면(HTML)이 이 값들을 꺼내 써서 표와 버튼을 그리기 때문**이에요. 서비스는 이 상자를 그대로 컨트롤러에 돌려줘요.

➡️ **넘기는 것:** `Page<Question>` 상자 → 다시 `QuestionController`로

### 6단계. 컨트롤러가 쟁반(Model)에 담고, 화면 파일을 지정해요

다시 2단계의 컨트롤러 코드로 돌아왔어요.

```java
model.addAttribute("paging", paging);
return "question/list";
```

1. `model.addAttribute("paging", paging)`: `Model`은 **컨트롤러에서 화면(HTML)으로 데이터를 보내는 쟁반**이에요. `"paging"`이라는 **이름표**를 붙여서 `Page` 상자를 올려요. 화면에서는 이 이름표로 꺼내요. 이름표를 `"abc"`로 바꾸면 화면에서도 `${abc}`로 꺼내야 해요.
2. `return "question/list"`: 이 문자열은 주소가 아니라 <strong>화면 파일의 이름(뷰 이름)</strong>이에요. 스프링이 앞에 `templates/`, 뒤에 `.html`을 붙여서 **`src/main/resources/templates/question/list.html`** 파일을 찾아요.

➡️ **넘기는 것:** 쟁반 `{ "paging" → Page 상자 }` + 화면 파일 `question/list.html` → Thymeleaf

### 7단계. Thymeleaf가 HTML을 만들어 브라우저로 보내요 (플레이팅)

<strong>Thymeleaf(타임리프)</strong>는 HTML 파일 안의 `th:` 로 시작하는 속성을 읽어서, 쟁반의 데이터를 채워 넣은 **완성된 HTML**을 만들어 주는 도구예요. 브라우저는 `th:` 같은 건 모르고, 완성된 HTML만 받아요.

```html
<tr th:each="question, loop : ${paging}">
    <td th:text="${question.subject}">게시글 제목</td>
</tr>
```

1. `${paging}`: 쟁반에서 `"paging"` 이름표가 붙은 것, 즉 `Page` 상자를 꺼내요.
2. `th:each="question, loop : ${paging}"`: 자바의 for문과 같아요. `Page` 상자 안의 질문 10개를 하나씩 꺼내서 `question`이라는 이름으로 `<tr>`(표의 한 줄)을 **10번 반복해서** 만들어요.
   - `Page`는 그 자체로 반복할 수 있는 객체라서 `paging.content`라고 쓰지 않아도 내용(10개)이 반복돼요.
   - `loop`는 **반복 상태 변수**예요. 지금 몇 번째 반복인지 알려 줘요. `loop.index`는 **0부터**, `loop.count`는 1부터 세요.
3. `${question.subject}`: 꺼낸 질문의 제목이에요. Thymeleaf에서 `.subject`라고 쓰면 실제로는 자바의 <strong>getter 메서드 `getSubject()`</strong>가 호출돼요. 마찬가지로 `paging.number`는 `getNumber()`, `paging.totalPages`는 `getTotalPages()`가 호출돼요.

➡️ **넘기는 것:** 완성된 HTML 문자열 → 브라우저가 받아서 화면에 표시

### 전체 흐름 한 줄 요약

> **주소의 `"2"`(글자)** → 컨트롤러가 **숫자 2**로 받음 → 서비스가 **주문서 Pageable(2, 10, 최신순)** 작성 → 리포지토리가 **SQL 2번**(10개 + 전체 개수) → **Page 상자** → 컨트롤러가 **Model에 "paging"으로** 담음 → Thymeleaf가 **HTML**로 그림 → 브라우저

<details><summary>✋ 확인 질문: `?page=2`일 때 SQL의 offset은 얼마이고, 왜 그 값인가요?</summary>

**20**이에요. offset은 "앞에서 건너뛸 개수"예요. page=2는 21~30번째 글이므로 앞의 20개(=2×10)를 건너뛰어요.
</details>

<details><summary>✋ 확인 질문: 컨트롤러의 `return "question/list"`는 주소로 이동하라는 뜻인가요?</summary>

아니에요. **화면 파일 이름**이에요. `templates/question/list.html`을 그리라는 뜻이에요. 주소로 이동시키려면 `"redirect:/question/list"`처럼 써야 해요. (이건 Day 4에서 다시 나와요.)
</details>

---

## 4. 화면에서 하는 계산 두 가지

화면(`list.html`)에는 계산식이 두 개 있어요. 객관식에서 숫자를 계산하는 문제로 나오기 좋으니 원리를 이해하고, 손으로 직접 계산해 보세요.

### 4-1. 글 번호: 왜 `305, 304, 303…`처럼 거꾸로 나올까요?

게시판은 보통 **최신 글이 맨 위**에 있고, **번호가 가장 커요**. 305개면 맨 위 글이 305번, 맨 아래(가장 오래된) 글이 1번이에요. 이 번호를 만드는 코드가 이거예요.

```html
<tr th:each="question, loop : ${paging}">
    <td th:text="${paging.getTotalElements - (paging.number * paging.size) - loop.index}"></td>
```

공식을 말로 풀면 이렇게 돼요.

> **글 번호 = 전체 개수 − (앞 페이지들에 있던 글 수) − (이 페이지에서 몇 번째 줄인지)**

- `paging.getTotalElements`: 전체 개수 305. 괄호가 없지만 스프링이 같은 이름의 메서드 `getTotalElements()`를 찾아 호출해 줘요. getter 규칙대로 `paging.totalElements`라고 써도 같은 값이에요.
- `paging.number * paging.size`: 앞 페이지들에 있던 글 수예요. page=2면 앞에 0, 1페이지가 있으니 2 × 10 = 20개예요.
- `loop.index`: 이 페이지 안에서 몇 번째 줄인지예요 (0부터).

공식의 세 숫자를 색으로 나눠서 보면 이렇게 돼요.

![그림 3. 글 번호 공식](img/03-numbering.svg)

파란색 305는 **고정**, 주황색 20은 **페이지마다 바뀌는 값**(page × 10), 초록색 index는 **줄마다 1씩 커지는 값**이에요. 그래서 한 페이지 안에서는 번호가 1씩 작아지고, 다음 페이지로 가면 10씩 작아진 곳에서 시작해요. 그림 2의 page 2 칸(285~276)과 같은 숫자가 나오는 것도 확인해 보세요.

다른 경우도 직접 계산해 볼게요.

| 상황 | 계산 | 번호 |
|---|---|---|
| page=0, 첫 줄 (index 0) | 305 − 0 − 0 | **305** |
| page=0, 둘째 줄 (index 1) | 305 − 0 − 1 | 304 |
| page=2, 첫 줄 (index 0) | 305 − 20 − 0 | **285** |
| page=2, 마지막 줄 (index 9) | 305 − 20 − 9 | 276 |
| page=30(마지막), 첫 줄 | 305 − 300 − 0 | 5 |

마지막 페이지(page=30)에는 글이 5개(번호 5~1)만 있어요.

### 4-2. 페이지 버튼: 왜 `1~10`, `11~20`처럼 10개씩 끊어서 보여 줄까요?

전체가 31페이지면 버튼 31개를 한 줄에 다 그리면 너무 길어요. 그래서 **10개씩 묶어서** 보여 줘요. 지금 14페이지(번호로 page=13)를 보고 있다면 `11 12 13 … 20` 버튼만 보이는 식이에요.

![그림 4. 페이지 버튼 묶음](img/04-buttons.svg)

맨 위 줄이 내부 페이지 번호 0~30이에요. 지금 보는 page 13이 들어 있는 <strong>주황색 묶음(10~19)</strong>만 화면 버튼으로 그려지고, 버튼 글자는 +1이라서 **11~20**이 돼요. 이제 이 묶음의 양 끝을 어떻게 계산하는지 코드로 볼게요.

이 묶음의 <strong>시작 번호(startPage)</strong>와 <strong>끝 번호(endPage)</strong>를 계산하는 코드가 이거예요.

```html
<th:block th:with="startPage=${(paging.number/10) * 10},
    endPage=(${(paging.totalPages == 0) ? 1 : (startPage + 9 < paging.totalPages ? startPage + 9 : paging.totalPages - 1)})">
```

`th:with`는 화면 안에서 **임시 변수**를 만드는 문법이에요. `startPage`와 `endPage` 두 변수를 만들고 있어요. 하나씩 볼게요.

**startPage = (현재 페이지 ÷ 10) × 10**
- 여기서 나눗셈은 **정수 나눗셈**(소수점 아래를 버리는 나눗셈)이에요.
- 현재 page=13이면 13 ÷ 10 = 1.3이 아니라 **1**이에요. 1 × 10 = **10**이에요.
- 즉, "10 단위로 내림"하는 계산이에요. page가 10~19면 모두 startPage=10이 돼요.

**endPage = startPage + 9, 단 전체 페이지를 넘으면 마지막 페이지에서 멈춤**
- 보통은 startPage + 9예요 (10개 묶음). page=13이면 10 + 9 = **19**예요.
- 그런데 마지막 묶음은 10개가 안 될 수 있어요. 전체가 31페이지(번호 0~30)인데 startPage=30이면, 30+9=39까지 그리면 안 되겠죠. 그래서 `startPage + 9 < totalPages`가 아니면 `totalPages - 1`(=30, 마지막 페이지 번호)로 잘라요.
- 앞의 `(paging.totalPages == 0) ? 1 : …`은 글이 하나도 없을 때를 위한 예외 처리예요. 사실 버튼 영역 전체가 `<div th:if="${!paging.isEmpty()}">` 안에 들어 있어서, 글이 없으면 버튼 자체를 그리지 않아요. (`th:if`는 조건이 참일 때만 그 태그를 그리는 문법이에요.)

**화면에 보이는 숫자는 +1을 해요.** 내부 번호는 0부터지만 사람은 1부터 세니까요. 버튼은 이렇게 만들어요.

```html
<li th:each="page: ${#numbers.sequence(startPage, endPage)}"
    th:classappend="${page == paging.number} ? 'active'" class="page-item">
    <a th:text="${page + 1}" class="page-link" href="javascript:void(0)" th:data-page="${page}"></a>
</li>
```

1. `#numbers.sequence(startPage, endPage)`: startPage부터 endPage까지의 숫자 목록을 만들어요. 예: `sequence(10, 19)` → 10, 11, …, 19
2. `th:each="page: ..."`: 그 숫자마다 버튼(`<li>`)을 하나씩 만들어요.
3. `th:text="${page + 1}"`: 버튼에 보이는 글자는 +1한 값이에요 (11, 12, …, 20).
4. `th:classappend="${page == paging.number} ? 'active'"`: 지금 보고 있는 페이지 버튼에는 `active` 클래스를 **덧붙여서** 파란색으로 강조해요.

| 현재 page | totalPages | startPage | endPage | 화면 버튼 |
|---|---|---|---|---|
| 0 | 31 | 0 | 9 | 1 ~ 10 |
| 13 | 31 | 10 | 19 | 11 ~ 20 |
| 27 | 31 | 20 | 29 | 21 ~ 30 |
| 30 | 31 | 30 | 30 | 31 |

### 4-3. 이전/다음 버튼과 `th:classappend`

```html
<li class="page-item" th:classappend="${!paging.hasPrevious} ? 'disabled'">
    <a class="page-link" href="javascript:void(0)" th:data-page="${paging.number-1}">이전</a>
</li>
```

1. `paging.hasPrevious`: 이전 페이지가 있는지(`hasPrevious()` 결과)예요. 첫 페이지(page=0)면 false예요.
2. `!`: 부정이에요. 그래서 `!paging.hasPrevious`는 "이전 페이지가 **없으면**"이에요.
3. `? 'disabled'`: 그 조건이 참이면 `disabled`(회색, 클릭 불가) 클래스를 붙여요.
4. **`th:classappend` vs `th:class`**: `classappend`는 원래 있던 `class="page-item"`을 그대로 두고 그 뒤에 **덧붙여요** → `class="page-item disabled"`. `th:class`를 쓰면 원래 값을 **덮어써서** `page-item`이 사라져요. 시험에 나오기 좋은 차이예요.

'다음' 버튼은 `!paging.hasNext`, '처음' 버튼은 `paging.number == 0`, '마지막' 버튼은 `paging.number == paging.totalPages-1`일 때 비활성화돼요. 원리는 같아요.

<details><summary>✋ 확인 질문: 전체 31페이지 중 page=27을 보고 있을 때, 화면에 보이는 버튼 숫자는?</summary>

startPage = (27/10)×10 = 2×10 = 20, endPage = 20+9 = 29 (29 < 31이라 그대로)
→ 내부 번호 20~29 → 화면 숫자는 +1 해서 **21 ~ 30**
</details>

---

## 5. 버튼을 누르면 어떻게 다시 1단계로 돌아갈까요?

페이지 버튼의 `<a>` 태그를 다시 보면 `href`에 주소가 없어요. `href="javascript:void(0)"`은 "클릭해도 아무 데도 가지 마"라는 뜻이에요. 대신 <strong>자바스크립트(JS)</strong>가 이동을 담당해요.

![그림 5. 버튼 클릭에서 다시 요청까지](img/05-click.svg)

①~④를 따라가 보세요. 버튼 속에 숨겨 둔 값(2)이 JS를 거쳐 hidden input으로 옮겨지고, 폼이 제출되면서 `?page=2` 주소가 만들어져요. 점선 화살표처럼 그림 1의 ①로 되돌아가요. (그림은 **올바르게 동작할 때**의 모습이에요. 교수님 코드에는 그림과 다른 곳이 한 군데 있는데, 아래 🐞에서 찾아봐요.) 필요한 부품은 세 개이고, 하나씩 코드로 볼게요.

**부품 1: 버튼에 숨겨 둔 페이지 번호 (`data-*` 속성)**
```html
<a class="page-link" href="javascript:void(0)" th:data-page="${page}">3</a>
```
- `th:data-page="${page}"`는 화면이 그려질 때 `data-page="2"`처럼 바뀌어요.
- `data-`로 시작하는 속성은 HTML이 정해 둔 <strong>"개발자가 마음대로 데이터를 숨겨 둘 수 있는 자리"</strong>예요. 화면에는 안 보이지만 JS가 읽을 수 있어요.

**부품 2: 숨겨진 폼 (hidden form)**
```html
<form th:action="@{/question/list}" method="get" id="searchForm">
    <input type="hidden" id="page" name="page" th:value="${paging.number}">
</form>
```
- 화면에 보이지 않는 폼이에요. `method="get"`이라서 제출하면 **`/question/list?page=값`** 주소로 요청이 가요.
- `name="page"`이기 때문에 쿼리스트링 이름이 `page`가 되고, 이것이 컨트롤러의 `@RequestParam(value = "page")`와 연결돼요.

**부품 3: 클릭하면 실행되는 JS**
```js
const page_elements = document.getElementsByClassName("page-link");
Array.from(page_elements).forEach(function (element) {
    element.addEventListener('click', function () {
        document.getElementById('page').value = this.dataset.name;
        document.getElementById('searchForm').submit();
    });
});
```
1. `getElementsByClassName("page-link")`: `page-link` 클래스가 붙은 모든 버튼을 찾아요.
2. `addEventListener('click', …)`: 각 버튼에 "클릭되면 이 함수를 실행해"라고 등록해요.
3. `this.dataset.○○○`: 클릭된 버튼(`this`)의 `data-○○○` 속성 값을 읽어요. **규칙은 `data-` 뒤의 이름이 그대로 `dataset.` 뒤의 이름이 된다는 거예요.** 예를 들어 `data-page` → `dataset.page`, `data-uri` → `dataset.uri`예요.
4. `document.getElementById('page').value = …`: 읽은 번호를 숨겨진 input에 넣어요.
5. `submit()`: 폼을 제출해요 → `/question/list?page=번호` 요청 → **다시 1단계부터 시작**해요.

🐞 **3번 규칙을 기억한 채로 위 JS 코드를 다시 보세요.** 버튼에는 `data-page`가 붙어 있는데 JS는 무엇을 읽고 있나요? 이것이 퀴즈 14번이에요. 정답은 퀴즈에서 직접 맞혀 보세요.

> **왜 굳이 링크 대신 폼 + JS를 쓸까요?**
> 지금은 page 하나만 보내니까 `th:href="@{/question/list(page=${page})}"` 링크 한 줄로도 충분해요. 그런데 다음 단계에서 **검색 기능**을 붙이면 "검색어 + 페이지 번호"를 함께 보내야 해요. 폼에 hidden input을 하나 더 넣으면 쉽게 해결되기 때문에 미리 이 구조로 만든 거예요.

<details><summary>✋ 확인 질문: `<a data-uri="/question/delete/3">`의 값을 JS에서 읽으려면?</summary>

`this.dataset.uri`예요. `data-` 뒤의 이름(`uri`)이 dataset의 이름이 돼요. (`question/detail.html`의 삭제 버튼이 실제로 이렇게 되어 있어요. 그 코드는 jQuery로 `$(this).data('uri')`를 써요.)
</details>

---

## 6. (선택) 디버거로 직접 눈으로 확인하기

MySQL이 켜져 있고 앱을 실행할 수 있을 때만 해 보세요. 시험에는 필요 없어요.

1. IntelliJ에서 `QuestionService.getList`의 `return paging;` 줄 번호 옆을 클릭해 빨간 점(브레이크포인트)을 찍어요.
2. 벌레 모양 Debug 버튼으로 실행하고, 브라우저에서 `localhost:8080/question/list?page=1`에 접속해요.
3. 프로그램이 그 줄에서 멈춰요. 아래 Variables 창에서 `pageable`과 `paging`을 펼쳐서 5단계 표의 값(number, size, totalElements 등)을 직접 확인해요.
4. Console 창에서 SQL 두 개(`limit`가 있는 select와 `count`)를 찾아요.

---

## 7. 시험 직전 요약

> **한 줄 핵심:** 페이징 = 필요한 10개만 DB에서 꺼내고(limit/offset), 전체 개수는 count로 따로 센다.

#### ① 흐름: 순서를 묻는 문제 대비

```text
주소 ?page=2                       "2" (글자)
 → 컨트롤러  @RequestParam int page  2 (숫자)
 → 서비스    PageRequest.of(2, 10, 최신순)   = Pageable (주문서)
 → 리포지토리 findAll(pageable)            = SQL 2번 (10개 + count)
 → Page<Question>                         = 결과 상자
 → model.addAttribute("paging", …)
 → templates/question/list.html
```

#### ② 꼭 외울 숫자와 공식

| 무엇 | 답 |
|---|---|
| 첫 페이지 번호 | **0** (1 아님) |
| offset (건너뛸 개수) | page × size |
| totalPages | 전체 개수 ÷ size, **올림** |
| 글 번호 | totalElements − number × size − loop.index |
| startPage | (number ÷ 10) × 10, 정수 나눗셈 |
| endPage | min(startPage + 9, totalPages − 1) |
| 화면에 보이는 버튼 숫자 | 내부 번호 **+ 1** |
| loop.index / loop.count | **0부터** / **1부터** |

#### ③ 용어 짝짓기

| 이것 | 뜻 |
|---|---|
| Pageable | 요청 **주문서** (page, size, sort), 입력 |
| Page | 결과 **상자** (내용 + 페이지 정보), 출력 |
| Sort 안의 "created" | 엔티티 **필드명** (DB 컬럼명 아님) |
| desc | 내림차순 = 최신 글이 위 |
| 화면의 paging.number | getNumber() 호출 (getter 규칙) |
| th:classappend / th:class | 덧붙이기 / 덮어쓰기 |
| th:data-page | HTML에선 data-page, JS에선 dataset.page |

#### ④ Page가 가진 메서드 ("없는 것은?" 문제 대비)

getContent · getNumber · getSize · getTotalElements · getTotalPages · hasPrevious · hasNext · isEmpty

#### ⑤ 자주 나오는 함정

| ❌ 틀린 생각 | ✅ 맞는 답 |
|---|---|
| page는 1부터 시작 | 0부터 |
| defaultValue 없이 page 없이 접속하면 page=0 | **400 에러** |
| findAll(Pageable) 선언을 지우면 에러 | JpaRepository가 이미 제공해서 그대로 동작 |
| 이전 버튼 비활성 조건 = hasPrevious | 앞에 느낌표: `!paging.hasPrevious` (다음 버튼도 `!paging.hasNext`) |
| JS에서 dataset.name | **dataset.page** (교수님 코드 버그 → page=undefined → 400) |
| 버튼 영역은 항상 그린다 | `th:if="${!paging.isEmpty()}"`일 때만 |

📖 더 보고 싶다면 (공식 문서): Spring Data JPA, Paging and Sorting
https://docs.spring.io/spring-data/jpa/reference/repositories/query-methods-details.html#repositories.special-parameters

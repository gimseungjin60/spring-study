# Day 1 — 페이징: `?page=2` 한 줄이 화면이 되기까지

교재 코드: `SBB_2026` (교수님 최신) = `Spring_A` (내 코드). 페이징 부분은 두 레포가 완전히 같습니다.

---

## 1. 왜 필요한가? (문제 상황)

질문이 300개라고 해 볼게요. `findAll()`을 쓰면 **300개를 한 번에 DB에서 꺼내서** 한 화면에 그립니다.
3만 개라면 DB, 메모리, 브라우저가 모두 느려집니다.
그래서 **"필요한 10개만 DB에서 꺼내고, 전체 개수는 따로 세자"**는 것이 페이징입니다.

---

## 2. 큰 그림: 데이터가 어디서 어디로 가나

```
[브라우저]  GET /question/list?page=2
    │   ① 쿼리스트링 "2" (문자열)
    ▼
[QuestionController.list]   @RequestParam(value="page", defaultValue="0") int page
    │   ② int 2  (스프링이 "2" → 2 변환)
    ▼
[QuestionService.getList(2)]
    │   ③ PageRequest.of(2, 10, Sort.by(Sort.Order.desc("created")))
    │      → Pageable 객체 { page=2, size=10, sort=created DESC }
    ▼
[QuestionRepository.findAll(pageable)]   (Spring Data JPA가 구현체를 자동 생성)
    │   ④ SQL 2번 실행
    │      select ... from question order by created desc limit 10 offset 20   ← 내용
    │      select count(*) from question                                       ← 전체 개수
    ▼
    ⑤ Page<Question> 객체
       { content=[Question 10개], number=2, size=10, totalElements=305, totalPages=31 }
    ▼
[Controller]  model.addAttribute("paging", paging)
    │   ⑥ Model에 "paging"이라는 이름표로 담김
    ▼
[question/list.html]  ${paging} 로 꺼내서 표 + 페이지 버튼 렌더링
    │   ⑦ HTML 문자열
    ▼
[브라우저]  페이지 버튼 클릭 → JS가 hidden input(page) 값 변경 → form GET 제출 → ①로 돌아감
```

> **offset = page × size** → 2 × 10 = 20. "앞의 20개는 건너뛰고 10개를 가져와라"라는 뜻입니다.

---

## 3. 단계별 코드 해설

### ③ Service: Pageable 만들기

```java
public Page<Question> getList(int page) {
    Pageable pageable = PageRequest.of(page, 10, Sort.by(Sort.Order.desc("created")));
    Page<Question> paging = questionRepository.findAll(pageable);
    return paging;
}
```

| 코드 | 의미 | 시험 포인트 |
|---|---|---|
| `PageRequest.of(page, size, sort)` | Pageable의 구현체를 만드는 정적 팩토리 | **page는 0부터 시작** |
| `Sort.Order.desc("created")` | created 기준 내림차순 = 최신 글이 위로 | `"created"`는 DB 컬럼명이 아니라 **엔티티 필드명** (BaseTimeEntity의 `created`) |
| 주석 처리된 `PageRequest.of(page, 10, Sort.Direction.DESC, "created")` | 같은 의미의 다른 오버로드 | 둘 다 정답 |

### ④ Repository

```java
Page<Question> findAll(Pageable pageable);
```
- `JpaRepository`가 이미 `PagingAndSortingRepository`를 상속하므로 **이 줄을 지워도 동작합니다.** 교수님은 보여주기 위해 명시한 것입니다.
- 반환 타입이 `Page`이므로 **count 쿼리가 추가로 1번** 나갑니다. (`List`면 1번, 참고로 `Slice`면 count 없이 1번)
- `show-sql: true`로 되어 있으니 콘솔에서 SQL 2개를 **직접 눈으로 확인**하세요.

### ② Controller

```java
@GetMapping("/list")
public String list(Model model,
                   @RequestParam(value = "page", defaultValue = "0") int page) {
    Page<Question> paging = questionService.getList(page);
    model.addAttribute("paging", paging);
    return "question/list";
}
```
- `defaultValue = "0"`이 없으면? `/question/list`로 들어올 때 page 파라미터가 없으므로 **400 에러**가 납니다 (`required` 기본값이 true).
- `"question/list"` 문자열은 → `templates/question/list.html`을 가리킵니다 (뷰 리졸버).

### ⑤ Page 객체가 가진 것 (템플릿에서 쓰는 이름)

| 메서드 | 템플릿 표기 | 예: 305개, page=2 |
|---|---|---|
| `getContent()` | `paging` 자체를 `th:each` | 10개 리스트 |
| `getNumber()` | `paging.number` | 2 (현재 페이지, 0부터) |
| `getSize()` | `paging.size` | 10 |
| `getTotalElements()` | `paging.totalElements` | 305 |
| `getTotalPages()` | `paging.totalPages` | 31 |
| `hasPrevious()` / `hasNext()` | `paging.hasPrevious` | true / true |
| `isEmpty()` | `paging.isEmpty()` | false |

> Thymeleaf에서 `paging.number`라고 쓰면 실제로는 `getNumber()`가 호출됩니다 (getter 규칙).

---

## 4. 화면 계산식 (필기에서 계산 문제로 나오기 좋은 부분)

### 4-1. 글 번호 (최신 글이 큰 번호)

```html
<tr th:each="question, loop : ${paging}">
  <td th:text="${paging.getTotalElements - (paging.number * paging.size) - loop.index}"></td>
```

**번호 = 전체 개수 − (현재 페이지 × 페이지 크기) − 반복 인덱스**

- `loop`는 반복 상태 변수이고, `loop.index`는 **0부터** 시작합니다.
- 305개, page=0 → 첫 줄 305, 둘째 줄 304, ...
- 305개, page=2 → 첫 줄 305 − 20 − 0 = **285**

### 4-2. 페이지 버튼 묶음 (10개씩)

```html
<th:block th:with="startPage=${(paging.number/10) * 10},
    endPage=(${(paging.totalPages == 0) ? 1 : (startPage + 9 < paging.totalPages ? startPage + 9 : paging.totalPages - 1)})">
```

- `startPage = (현재페이지 / 10) * 10`: **정수 나눗셈**이라 13/10 = 1이고, 1×10 = 10입니다.
- `endPage = startPage + 9`. 단, 전체 페이지를 넘으면 `totalPages - 1`로 자릅니다.
- 화면에 보이는 숫자는 `page + 1`입니다 (내부는 0부터, 사람은 1부터).

| 현재 number | startPage | endPage | 화면 버튼 |
|---|---|---|---|
| 0 | 0 | 9 | 1 ~ 10 |
| 13 | 10 | 19 | 11 ~ 20 |
| 30 (마지막, total 31) | 30 | 30 | 31 |

### 4-3. 버튼 비활성화 `th:classappend`

```html
<li class="page-item" th:classappend="${!paging.hasPrevious} ? 'disabled'">
```
- 조건이 참이면 기존 class 뒤에 `disabled`를 **덧붙입니다** (`th:class`는 덮어쓰기, `classappend`는 추가).
- 현재 페이지 버튼에는 `active`를 붙입니다.

### 4-4. 버튼 클릭 → 서버 요청 (JS + hidden form)

```html
<a class="page-link" href="javascript:void(0)" th:data-page="${page}">
...
<form th:action="@{/question/list}" method="get" id="searchForm">
    <input type="hidden" id="page" name="page" th:value="${paging.number}">
</form>
```
```js
document.getElementById('page').value = this.dataset.name;   // ← ??? (QUIZ 14번)
document.getElementById('searchForm').submit();
```
- `th:data-page="3"` → 렌더링 결과는 `data-page="3"`이고, JS에서는 `element.dataset.page`로 읽습니다.
- 왜 링크(`href`)를 바로 쓰지 않고 form을 쓸까요? 나중에 **검색어(kw)를 같은 form에 hidden으로 넣어** 페이지와 검색어를 함께 보내기 위해서입니다. (보통 다음 단계가 검색 기능입니다.)

---

## 5. (선택 · MySQL 실행 필요) 디버거로 직접 확인하기

1. IntelliJ에서 `QuestionService.getList`의 `return paging;` 줄에 브레이크포인트를 겁니다.
2. Debug 모드로 실행 → 브라우저에서 `localhost:8080/question/list?page=1`에 접속합니다.
3. Variables 창에서 `pageable`과 `paging`을 펼쳐 **number, size, totalElements, content 개수**를 확인합니다.
4. 콘솔에서 SQL 2개(`limit`/`offset`이 있는 select와 `count`)를 찾습니다.
5. 데이터가 적으면 `QuestionRepositoryTest.testLargeData`의 주석을 풀고 300개를 넣어 보세요.
   (현재 `createQuestion(questionDto)` 오버로드가 없어서 주석 처리되어 있습니다. 작성자 없이 저장하면 `author`가 `nullable = false`라 실패하니, Member 하나를 조회해서 넣어야 합니다. 이것도 생각해 볼 거리예요.)

---

## 6. 시험 직전 요약 (이것만은 외우기)

- `PageRequest.of(page, size, Sort)` / **page는 0부터**
- `Page<T> findAll(Pageable)` → **SQL 2번** (내용 + count)
- `Sort`에 쓰는 이름 = **엔티티 필드명**
- `@RequestParam(value="page", defaultValue="0") int page`
- 번호 = `totalElements - number*size - loop.index`
- `startPage = (number/10)*10`, `endPage = min(startPage+9, totalPages-1)`
- `th:classappend`, `hasPrevious`/`hasNext`, `#numbers.sequence(start, end)`
- `th:data-page` ↔ `dataset.page`

📖 공식 문서 한 페이지: Spring Data JPA — Paging and Sorting
https://docs.spring.io/spring-data/jpa/reference/repositories/query-methods-details.html#repositories.special-parameters

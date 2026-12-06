# Day 1 퀴즈: 페이징 (객관식 15문항 · 40분)

> AI 끄고, LESSON.md 덮고 풀기. 답은 맨 아래 답안표에 적고 커밋 → `ANSWER.md`로 채점

**1.** `PageRequest.of(page, size, sort)`에서 첫 번째 페이지를 뜻하는 `page` 값은?
① 0  ② 1  ③ -1  ④ 10
 // 2
**2.** 질문이 305개일 때 `?page=2`로 `Page<Question> findAll(Pageable pageable)`을 호출하면 실행되는 SQL은 몇 번인가?
① 1번  ② 2번  ③ 페이지 크기만큼  ④ 전체 글 개수만큼
 // 2
**3.** `Sort.Order.desc("created")`의 `"created"`가 가리키는 것은?
① DB 컬럼명  ② 테이블명  ③ HTML input의 name  ④ 엔티티 필드명
 // 4
**4.** 컨트롤러의 `@RequestParam(value = "page", defaultValue = "0") int page`에서 `defaultValue`를 지우고 `/question/list`로 접속하면?
① page=0으로 정상 동작  ② page에 null이 들어감  ③ 400 Bad Request  ④ 404 Not Found
 // 3
**5.** 다음 중 `Page` 객체가 제공하는 메서드가 **아닌** 것은?
① `getTotalElements()`  ② `getTotalPages()`  ③ `hasNext()`  ④ `getOffsetCount()`
 // 모름
**6.** Thymeleaf에서 `${paging.number}`라고 쓰면 실제로 호출되는 메서드는?
① `getNumber()`  ② `number()`  ③ `getPageNumber()`  ④ `size()`
//1
**7.** `th:each="question, loop : ${paging}"`에서 `loop.index`의 첫 값은?
① 0  ② 1  ③ `paging.number`  ④ `paging.size`
//1
**8.** 전체 글이 305개이고 페이지 크기가 10일 때 `totalPages`는?
① 30  ② 30.5  ③ 31  ④ 305
//3
**9.** 위 조건에서 `?page=2`를 요청할 때 SQL의 offset 값은?
① 2  ② 10  ③ 20  ④ 30
//3
**10.** 위 조건에서 `?page=2` 화면의 **첫 번째 행** 번호는? (번호 = `totalElements - number*size - loop.index`)
① 305  ② 295  ③ 285  ④ 276
//모름
**11.** `startPage=(number/10)*10`, `endPage=min(startPage+9, totalPages-1)`이고 totalPages=31, number=27일 때 화면에 보이는 버튼 숫자(`page+1`) 범위는?
① 1~10  ② 21~30  ③ 20~29  ④ 28~31
//2
**12.** `th:class`와 `th:classappend`에 대한 설명으로 옳은 것은?
① `classappend`는 기존 class를 덮어쓴다
② 두 속성은 완전히 같다
③ `classappend`는 id 속성을 바꾼다
④ `classappend`는 기존 class 뒤에 값을 덧붙인다
//1
**13.** '이전' 버튼에 `disabled`를 붙이는 조건으로 알맞은 것은?
① `${paging.hasPrevious}`  ② `${!paging.hasPrevious}`  ③ `${paging.hasNext}`  ④ `${paging.number == paging.totalPages-1}`
//모르겟음
**14.** 다음 코드에서 페이지 버튼을 누르면 어떻게 되는가? (`page`, `searchForm`은 LESSON의 숨겨진 폼과 같다)
```html
<a class="page-link" href="javascript:void(0)" th:data-page="${page}">2</a>
<script>
  element.addEventListener('click', function () {   // element = 위 버튼
    document.getElementById('page').value = this.dataset.name;
    document.getElementById('searchForm').submit();
  });
</script>
```
① 정상적으로 2페이지로 이동한다
② 항상 1페이지로 이동한다
③ 404 에러가 난다
④ `page=undefined`가 전송되어 400 에러가 난다
//4
**15.** `QuestionRepository`에서 `Page<Question> findAll(Pageable pageable);` 선언을 지우면?
① `JpaRepository`가 이미 제공하므로 그대로 동작한다
② 컴파일 에러
③ 페이징 없이 전체가 조회된다
④ 런타임 에러
//1
---

## 답안표 (여기에 적고 커밋)

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|   |   |   |   |   |   |   |   |   |    |    |    |    |    |    |

점수: 10 / 15

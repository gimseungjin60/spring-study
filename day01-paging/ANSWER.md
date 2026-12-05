# Day 1 정답 · 해설 (⚠️ 다 풀고 나서 열기)

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ① | ② | ④ | ③ | ④ | ① | ① | ③ | ③ | ③ | ② | ④ | ② | ④ | ① |

## 해설
1. 페이지 번호는 **0부터** 시작합니다. 화면의 "1페이지"는 page=0입니다.
2. ① `order by ... limit/offset`으로 그 페이지 내용을 조회하고, ② `select count(*)`로 전체 개수를 셉니다. count가 있어야 `totalPages`를 계산할 수 있습니다. (마지막 페이지처럼 개수를 계산으로 알 수 있으면 count를 생략하기도 하지만, page=2는 해당 없음)
3. JPA는 **엔티티 필드명** 기준으로 정렬하고, SQL로 바꿀 때 컬럼명으로 변환합니다.
4. `@RequestParam`은 기본이 `required=true`라서 값이 없으면 400(MissingServletRequestParameterException)이 납니다.
5. `getOffsetCount()`라는 메서드는 없습니다. offset은 `Pageable.getOffset()`에 있습니다.
6. Thymeleaf는 `.number`를 getter 규칙에 따라 `getNumber()`로 호출합니다. `getPageNumber()`는 `Pageable`의 메서드입니다.
7. `index`는 0부터, `count`는 1부터 시작합니다.
8. 305 / 10 = 30.5이고, 남는 5개도 한 페이지가 필요하므로 **31**입니다.
9. offset = page × size = 2 × 10 = **20**
10. 305 − 2×10 − 0 = **285** (마지막 행은 276)
11. startPage = (27/10)×10 = 20 (정수 나눗셈), endPage = min(29, 30) = 29 → 화면 숫자는 +1 해서 **21~30**. ③ 20~29는 내부 번호를 그대로 쓴 함정입니다.
12. `classappend`는 **추가**, `th:class`는 **덮어쓰기**입니다.
13. 이전 페이지가 **없을 때** 비활성화해야 하므로 `!paging.hasPrevious`입니다. ④는 '마지막' 버튼의 조건입니다.
14. `th:data-page` → `data-page` → JS에서는 `dataset.page`로 읽어야 합니다. `dataset.name`은 없는 값이라 `undefined`가 되고, input에는 글자 `"undefined"`가 들어가 `?page=undefined`로 전송됩니다. 이를 `int`로 변환하지 못해 400(MethodArgumentTypeMismatchException)이 납니다. **교수님 코드와 내 코드에 실제로 있는 버그**입니다. 고치는 방법: `this.dataset.page`
15. `JpaRepository` → `PagingAndSortingRepository` 상속 구조라서 `findAll(Pageable)`이 이미 있습니다. 교수님은 보여주기 위해 적은 것입니다.

---

## (시험 후 선택) 손코딩: 질문 상세 화면의 답변을 5개씩 페이징
1. `AnswerRepository`: `Page<Answer> findByQuestion(Question question, Pageable pageable);`
2. `AnswerService.getList(Question question, int page)`: `PageRequest.of(page, 5, Sort.by(Sort.Order.desc("created")))`
3. `QuestionController.detail`에 `@RequestParam(value="page", defaultValue="0") int page`를 추가하고, 모델에 `answerPaging`을 담기
4. `detail.html`의 반복 대상을 `question.answerList`에서 `answerPaging`으로 바꾸고, 이전/다음 링크 추가
   `th:href="@{/question/{id}(id=${question.id}, page=${answerPaging.number + 1})}"`
5. 함정: `AnswerController.createAnswer`가 검증에 실패하면 `question/detail`을 다시 그립니다. 이 경로에도 `answerPaging`을 담아야 화면이 깨지지 않습니다.

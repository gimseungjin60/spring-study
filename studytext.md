#나혼자 공부하면서 배운 점 작성
로그인 전체 실행 순ㅇ서
1. 로그인 필터 -> 데이터를 갖고옴
2. AuthenticationManager 
-> 인증 처리를 담당
3. loadUserbyUsername()
DB에서 사용자 조회
4. PasswordEncoder.matches()
입력 비밀번호와 저장된 해시 비교
5. 인증 성공
authentication 객체 생성 및 SecuryContext에 저장
6. 세션 유지
 
권한 검사 -> hasRole

requestmatchers("/admi/**").hasRole("Admin")

requestMatchers() -> 인가 규칙을 적용해주는 메서드 

@PreAuthorize 프리어소라이즈 
preauthorize -> Spring Security에서 특정 메서드가 실행되기 전
사용자의 권한을 미리 검사하는 어노테이션 

-> 자격이 없으면 실행 안함 자격이 있으면 실행 


@PreAuthorize("isAuthenticated()")
-> 로그인 하지 않은 사용자는 해당 메서드를 사용할 수 없음.


@GetMapping("/create") -> create 화면 부분 출력(화면만 출력임 페이지)
public string create(Principal princial) {
  String username = principal.getName(); -> Principal은 현재 로그인한 사용자를 나타내는 정보임 뒤에 getName을 붙인거면 현재로그인한 사용자의 이름을 갖고오는것임

  return "question/create";
}


---------------------------------------------------
화면 보안 Thymeleaf에서 사용하는 보안 속성 :
<li sec:authorize = 'isAnonymois()"> -> isAnonymous 어나니먼스는 비로그인 사용자를 뜻함
is Authenticated() -> 로그인 사용자를 뜻함
haRole("ADMIN") -> 관리자 권한 사용자 확인.

근데 왜 화면에서 버튼을 숨겼는데 Controller에서도 권한을 검사할까 ?
-> 사용자가 직접 URL을 입력하거나 개발자 도구로 요청을 보낼 수 있기 때문에 
외부 버튼이 사라지더라도 이중 차단을 진행해야 함.
화면에 숨기는것이 보안의 수단은 아님. 서버에서 반드시 이중 차단 필요 .

Auditing -> 작성일, 수정일, 작성자 등을 자동으로 기록 시키는 기능.
modified -> 수정된 이란뜻 그래서 
@LastModifiedDate -> 수정된 날짜
@CreateDate -> 생성 날짜 
@CreateBy -> 생성한 사용자
@LastModifiedBy - > 마지막 수정한 사용자
@MappedSuperclass -> 부모 클래스의 매핑 정보를 자식 엔티티에 전달하는것.





=================================================================================================
Day 4 - DI, Ioc, JPA, Thymeleaf 
DI(Dependency Injection) - 의존성 주입
"객체가 필요한 다른 객체를 직접 만들지 않고 외부에서 잔달받는 것임"

public class OrderManager{
 private CarMaker maker = new KiaMaker();
 } -> 이렇게 직접 객체를 생성하면 KiaMaker를 HyundaiMaker로 바꿀 때 코드를 수정해야함.



 DI 적용 시
 public class OrderManager{
  private final Carmaker maker;
  public OrderManager(CarMaker maker) {
   this.maker = maker;
  }
 } -> 필요한 객체를 외부에서 전달 받을 수 있음.


Ioc(Inversion of control) : 제어의 역전
객체의 생성과 관리 권한을 개발자가 아닌 스프링 컨테이너가 담당하는 것임.
DI -> 필요한 객체를 외부에서 주입
IOC -> 객체 생성 및 관리 권한을 외부 컨테이너에 위임 (약간 DI 상위 버전이라고 생각?)
Bean -> 스프링 컨테이너가 관리하는 객체임 그래서 단일 클래스만 불러와 실행 가능하다고 들음 @Bean
Container -> Bean을 생성하고 관리하는 공간.

관련 어노테이션으로는
@Component -> 일반적인 Bean을 등록함.
@Controller -> 컨트롤러 Bean을 등록
@Service -> 서비스 Bean 등록.
@Repositoy -> 데이터 접근 Bean 등록
@Autowired -> 의존성 주입
@Qualifier -> 주입할 Bean 지정
@Bean -> 메서드 반환 객체를 Bean으로 등록
@configuration -> 설정 클래스를 지정하는 것.
참 많다 ;

여기서 제일 중요한 세가지는
@Component -> 클래스를 Bean으로 등록
@Bean -> 메서드의 반환객체를 Bean으로 등록하는 것임.
@Qualifier("hyundai") -> 특정 이름의 Bean 선택.

























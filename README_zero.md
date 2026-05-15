<h1>파고들기</h1>
<p>Thymeleaf</p>

${...} : 변수식 (Variable Expression)
- 내부적으로 Spring EL(Spring Expression Langauage)를 사용하여 해석함
- 컨텍스트: HttpServletRequest의 Attribute에 담긴 객체나 Spring의 Model 객체에 접근 
    - HttpServletRequest의 Attribute란?
      - HTTP 요청을 수행할 때마다 동적으로 생성되는 자바 '객체'
      - 이 객체는 하나의 HTTP 요청이 시작이 되어서 응답(Response)이 나갈 때까지의 생명주기(lifeCycle)를 가짐
    - Model이란?
      - org.springframework.ui.Model은 스프링 MVC가 제공하는 인터페이스임
      - 컨트롤러 메서드의 파라미터로 Model을 선언하면, 스프링은 내부적으로  
        BindingAwareModelMap이라는 구현체를 주입  
        이 역시 내부적으로는 자바의 Map<String, Object>를 확장한 형태
      - 존재이유 (추상화): Servlet API(HttpServletRequest)에 종속되지 않는 순수한 자바객체 기반의 (POJO)  
        를 작성하기 위해 존재함 컨트롤러가 서블릿 컨테이너의 API를 직접 알 필요 없이,  
        뷰(View)에 전달할 데이터만 인터페이스에 담도록 격리하는 역할을 함
      
        [Controller] -> Model에 데이터 세팅  
               |  
        [DispatcherServlet] -> 컨트롤러 반환 후 View 처리 시작  
        |  
        [ThymeleafView] -> Model 데이터를 HttpServletRequest Attribute로 복사 (exposeModelAsRequestAttributes)  
        |  
        [Thymeleaf Engine] -> HttpServletRequest.getAttribute()를 통해 SpEL 해석  


# 기존의 동적/정적 컨텐츠 처리 방법
1. `DynamicResourceResponseHandler`를 통해 등록된 Router 중 요청한 url이 존재하는지 확인한다.
   1. 있다면 함수형 인터페이스로 구현한 Business를 호출하여 비즈니스 로직을 처리하고 `Response.write()`를 진행한다.
   2. 만약 없다면, 해당 경로 뒤에 `"/index.html"`을 붙여 `StaticResourceResponseHandler`에게 요청을 넘겨줍니다.
2. 핸들러에서 `Files.readAllByte(new File("경로"))`에 파일이 존재하다면 `Response.write()`를 진행한다.
   3. 만약 파일이 없다면, 404를 `Response.write()` 한다.

# 해당 방식의 문제점
1. RequestHandler에서 SocketTimeOut을 관리하다보니, ResponseHandler에 대해 전부 throws IOException을 붙여줘 예외가 전파되게 해야 한다.
   > 만약 종단에서 SocketTimeoutException이 발생할 경우 그리 큰 차이는 아니겠지만 예외 전파가 너무 많은 계층을 타고 진행되는 점이 좋지 않아 보였습니다... 또한, 디버깅에서도 안 좋은 점이 분명 있을 거라 생각해습니다.
2. 현재 StaticResourceResponseHandler로 웹서버 내부의 모든 파일에 대해 접근이 가능하다.
   > 단순 파일 경로를 통해 Files.readAllByte를 하기 때문에 파일 경로만 알고 있다면 내부 소스 접근이 가능합니다...
3. 동적 HTML을 구현하기 위해서 단순히 동적/정적 핸들러를 호출하는 방식 보다는 동적에서 처리한 결과를 정적에 적용해주는 방식이 되어야 한다.
   > 현재 동적/정적 핸들러가 stream에 의한 순차적으로 호출되기에 동적에서 얻은 결과를 그대로 넘기기 어렵습니다.
   
## 1차 해결 방식
> 1. 예외 전파 및 구조 개선 (문제 1 해결) 기존에 깊게 중첩되던 호출 구조를 개선하기 위해, RequestHandler가 Handler를 가져와 직접 실행하는 구조로 변경합니다. 이를 통해 불필요한 예외 전파(throws IOException)를 줄이고 디버깅 편의성을 높입니다.
> 2. 정적 리소스 보안 강화 (문제 2 해결) 단순 파일 경로 접근 방식을 차단합니다. 접근 가능한 리소스 디렉토리(예: /static)를 지정하고, 경로에 상위 폴더 이동 문자(..)가 포함된 경우 요청을 거부하여 보안 취약점을 해결합니다.
> 3. MVC 패턴 도입 (문제 3 해결 - 핵심) Spring MVC와 타임리프의 동작 방식을 참고하여 동적 렌더링 구조를 개편합니다.
>     - 라우팅 전략: 요청된 URL이 동적 매핑 정보(Router)에 없다면, 자동으로 정적 리소스 핸들러로 넘기는(Fallback) 전략을 취합니다.
>     - 데이터와 뷰의 분리: 핸들러가 직접 스트림에 쓰는 대신, 비즈니스 로직의 결과 데이터를 Model에 담고, 사용할 HTML 템플릿(View) 이름을 반환하도록 합니다. 이후 별도의 렌더러가 Model의 데이터를 View에 적용하여 최종 HTML을 완성하는 방식을 도입하겠습니다.

## 해결하고 나니...
- 해당 방식을 사용하고 나니 구현과정에서 클래스를 수정할 일이 너무 많았습니다...
- 특히 동적 렌더링이 필요한 url path에 대해서 등록할 때 route 정보를 계속 매핑해주어야 되는 부분이 발생했습니다.
- 이 외에도 많은 수정을 해야 되다 보니 클래스 구현부터 문제가 있다는 생각이 들었습니다.

# 그래서 생각한 방식 : Spring MVC를 참고하자
- 혼자 생각해낸 방식보다는 현재 잘 쓰이는 기술을 참고하여 해당 방식이 더 도움이 될 것 같아 잘 쓰이는 Spring MVC에 대해 깊은 공부를 하고 해당 방식을 적용할까 합니다..!
- Spring MVC는 다음과 같이 프론트 컨트롤러 패턴과 Model, View, Controller를 사용한 MVC 패턴을 적용하여 구현되어 있습니다.

![Spring MVC](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdna%2FbN3Slf%2FbtrDFadKzx5%2FAAAAAAAAAAAAAAAAAAAAAN3J8cChJ9RBBcXZqAYWA5q9SGbNDiWqMuvbO7JKuFxc%2Fimg.png%3Fcredential%3DyqXZFxpELC7KVnFOS48ylbz2pIh7yKj8%26expires%3D1769871599%26allow_ip%3D%26allow_referer%3D%26signature%3DaUIKp8NDXWZvy7qQFdlOMhS2eAI%253D)

## 코드에서의 SpringMVC 동작 방식 - JAR 방식(Spring이 Tomcat을 실행하는 방식)
1. 먼저 `SpringApplication.run()`할 경우 `ApplicationContext`가 생성됨.
2. 생성됨에 따라 리플렉션을 사용하여 `Class.forName()`으로 특정 어노테이션이 붙은 클래스들을 빈으로써 싱글톤으로 관리함.
   - 또한, 해당 Handler에 대한 정보는 ApplicationContext에 의해 생성되고, HTTP 요청 값(요청 메서드, 요청 값, 요청 파라미터 등)을 기준으로 Handler를 매핑해둔다.
   - 구체적인 매핑하는 방식은 Request 메세지에 존재하는 여러 값들을 기반으로 실행하기 때문에 깊게 보지는 않았습니다 ㅎㅎ..
3. 이후 Tomcat 실행하여 연결 대기
4. 연결이 들어온 경우 ThreadPool에서 Thread를 가져옴
5. 들어온 HttpMessage를 파싱하여 HttpRequest객체와 HttpResponse 객체를 생성하여 가져온 Thread에게 넘겨주면서 실행.
5. 실행된 Thread는 받은 정보로 doDispatch 메서드를 실행
6. doDispatch 메서드 내부에서 HttpRequest 정보(`RequestMappingInfo`)을 키로 사용하는 HandlerMapping에서 HttpRequest로 `HandlerExecutableChain`를 가져옴.
   - 이때 원래 매핑된 정보에 대해서 Handler를 저장하고 있다가 반환할 때, `HandlerExecutableChain` 형태로 `InterceptorList + Handler`로 새로 객체를 생성하여 반환한다.
   - `HandlerExecutableChain`은 내부적으로 `applyPreHandle, applyPostHandle, handle` 메서드를 가지게 된다.
7. 다음으로는 DispatcherServlet이 들고 있는 `List<HandlerAdapter>`를 통해 순회하며 지원하는 인터페이스 타입인지 검사해보고 해당 핸들러를 가져온다.
   - HandlerAdapter는 `WebMvcAutoConfiguration`에서 생성이 되는데, 생성이 끝나고 afterPropertiesSet이 호출되면 여기서 ArgumentResolver 등을 가지게 된다.
   - HandlerAdapter와 같은 경우에는 ArgumentResolver와 같은 여러 도구들을 스스로 생성하거나, 주입을 받는 방식으로 가지고 있는다.
8. 그 다음부터 잘 아는 handlerExecutableChain에 저장된 interceptorList가 정순으로 실행되고, handlerAdapter, handler, interceptorList 역순으로 실행된다.
   - `applyPreHandle`은 등록된 interceptorList를 정순으로 실행하고, `applyPostHandle`은 interceptorList를 역순으로 실행한다.
9. 반환된 ModelAndView로 렌더링한 결과를 HttpResponse 객체에 쓴 다음, return하여 해당 response 객체를 tomcat이 OutputStream에 write하여 응답이 되돌아 간다.

## 위의 SpringMVC에서 참고할 점은..?
- 때문에 정적 처리는 접근 가능한 resource 폴더를 설정할 수 있게 또는 추가할 수 있게 만들면 되겠다는 생각을 하게 되었습니다!
- 그래서 동적 처리에 집중하려고 하는데 현재 저는 미리 Router에서 Handler의 앞단에 HandlerAdapter 로직을 람다로 감싸서 매핑해두었는데 너무 비효율적으로 보입니다..
  1. Routing 정보마다 하나하나 ArgumentResolver를 등록해줘야 한다는 점이 큰 것 같습니다.
  2. 개인적으로 기존 방식은 함수형 인터페이스를 사용해 하나의 추상 메서드로 익명클래스/람다를 만들어 사용하기 때문에 (req, res)만을 전달 받아야만 한다는 점입니다.
  3. Router를 등록할 때마다 TotalRouteMapping에 추가해줘야 한다는 점입니다.
- 더 많지만 위의 이유들은 모두 `OCP의 원칙에 위배`됩니다 그래서 직접적으로 코드 상에서 호출하는 방식이 아닌 동적으로 구현된 클래스(Router, BusinessHandler)를 가져오는 방식이 필요하다고 생각했습니다..!
- 그래서 저는 SpringMVC가 했던 것처럼 리플렉션 API의 Class.forName을 사용해서 router, business 패키지에 등록된 클래스들을 가져오도록 하고자 합니다...
  - 캡슐화라는 장점을 깨버리지만 저는 다음과 같은 이유 때문에 해당 방식을 쓰려고 합니다!
    1. **제어의 역전 (IoC)을 통한 프레임워크화** : <br/>기존에는 개발자(저)가 직접 main이나 Router 설정 클래스에서 "이 URL엔 이 함수를 써"라고 명시적으로 호출(Call)했습니다. 하지만 리플렉션을 사용하면, 서버가 구동될 때 알아서 클래스를 찾고 인스턴스를 생성하여 관리하게 됩니다. 이는 `"개발자는 비즈니스 로직(Handler)만 작성하고, 호출과 관리는 프레임워크(서버)에 위임"`하는 IoC 구조를 완성하여, OCP(개방-폐쇄 원칙)를 가장 확실하게 지키는 방법입니다.
    2. **유연한 파라미터 바인딩 (Method Signature의 해방)** : <br/>현재의 (req, res) 고정 파라미터 구조는 HTTP 요청을 처리하기 위한 `저수준의 껍데기`를 비즈니스 로직까지 강제합니다. 리플렉션의 Method.getParameters()를 활용하면, 실행 시점에 메서드가 원하는 파라미터(예: UserDto, HttpSession, String userId)가 무엇인지 분석할 수 있습니다. 이를 통해 ArgumentResolver가 동적으로 필요한 값을 주입해 줄 수 있어, **핸들러는 더 이상 req, res에 종속되지 않고** 순수한 비즈니스 로직에만 집중할 수 있습니다.
    3. **인프라 로직과 비즈니스 로직의 분리** : <br/>기존 방식은 라우팅 매핑 코드에 ArgumentResolver 등록이나 Adapter 감싸기 같은 인프라 코드가 덕지덕지 붙어 있어야 했습니다. 리플렉션을 사용하면 `"어떻게 실행할 것인가(How - Adapter/Resolver)"는 서버 엔진 내부에 숨기고, `"무엇을 할 것인가(What - Handler)"`는 패키지 내부에 격리할 수 있습니다. 결과적으로 Router 클래스에는 단 한 줄의 매핑 코드도 남지 않게 되어 유지보수성이 극대화됩니다.
  - 다른 방법으로는 과제의 제약 조건인 추가 의존성 없이 pure 코드로 만들 방법으로 Java SPI가 있긴했지만, 라우터에 대한 내용을 중앙 설정파일에 기록해야 하기에 개인적으로는 여전히 OCP 원칙에 위배된다고 생각해서 선택하지 않았습니다!

# 결론: 나의 코드에 적용한 방식과 후기
- `ÀpplicationContext`클래스를 생성해서 중앙에서 Handler, Interceptor, HandlerAdapter 등등의 객체 생성 관리를 일원화하는 방식을 적용했습니다!
- 리플렉션 API를 사용해서 자동으로 특정 패키지 내에 존재하는 각 타입들을 scan하여 List 내에서 저장해두고 있는 것입니다!
- 모두 List에 저장이 끝났다면 이중 Map 구조로 urlPath와 requestMethod로써 각 요청을 처리할 HandlerMethod를 등록해두는 방식을 적용했습니다.
- 때문에 인프라 코드와 Handler 코드의 결합도가 사라져 둘 사이에 코드 간 결합도가 사라지게 되어 Handler 코드 작성시 인프라 코드에 대해 생각할 필요가 없게 되었습니다 ㅎㅎ
- 해당 구현 과정에서 WS/WAS의 경계 또한 명확히 분리 되도록 리팩토링 하면서 더 편한 디버깅이 가능해졌다고도 생각합니다.
- 앞으로도 이번에 리팩토링한 구조를 활용해 OOP를 잘 지키는 방식으로 코드를 짜나가겠습니다!
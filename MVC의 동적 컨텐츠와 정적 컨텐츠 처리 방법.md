# 기존의 동적/정적 컨텐츠 처리 방법
1. `DynamicResourceResponseHandler`를 통해 등록된 Router 중 요청한 url이 존재하는지 확인한다.
   1. 있다면 함수형 인터페이스로 구현한 Business를 호출하여 비즈니스 로직을 처리하고 `Response.write()`를 진행한다.
   2. 만약 없다면, 해당 경로 뒤에 `"/index.html"`을 붙여 `StaticResourceResponseHandler`에게 요청을 넘겨줍니다.
2. 핸들러에서 `Files.readAllByte(new File("경로"))`에 파일이 존재하다면 `Response.write()`를 진행한다.
   3. 만약 파일이 없다면, 404를 `Response.write()` 한다.

# 해당 방식의 문제점
1. RequestHandler에서 SocketTimeOut을 관리하다보니, ResponseHandler에 대해 전부 throws IOException을 붙여줘야 한다.
   > 호출하는 콜 스택이 6단계`(RequestHandler -> ResourceType -> DynamicHandler -> TotalRouteMapping -> UserRouter -> UserBusinessLogic)`를 거치다 보니 throws 구문을 다 붙여야 한다.
2. 현재 StaticResourceResponseHandler로 웹서버 내부의 모든 파일에 대해 접근이 가능하다.
   > 단순 파일 경로를 통해 Files.readAllByte를 하기 때문에 파일 경로만 알고 있다면 내부 소스 접근이 가능합니다...
3. 동적 HTML을 구현하기 위해서 단순히 동적/정적 핸들러를 호출하는 방식 보다는 동적에서 처리한 결과를 정적에 적용해주는 방식이 되어야 한다.
   > 현재 동적/정적 핸들러가 stream에 의한 순차적으로 호출되기에 동적에서 얻은 결과를 그대로 넘기기 어렵습니다.
   
# 생각한 방식 : Spring MVC를 참고하자
- 혼자 생각해낸 방식보다는 현재 잘 쓰이는 기술을 참고하여 해당 방식이 더 도움이 될 것 같아 잘 쓰이는 Spring MVC에 대해 깊은 공부를 하고 해당 방식을 적용할까 합니다..!
- Spring MVC는 다음과 같이 프론트 컨트롤러 패턴과 Model, View, Controller를 사용한 MVC 패턴을 적용하여 구현되어 있습니다.

![Spring MVC](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdna%2FbN3Slf%2FbtrDFadKzx5%2FAAAAAAAAAAAAAAAAAAAAAN3J8cChJ9RBBcXZqAYWA5q9SGbNDiWqMuvbO7JKuFxc%2Fimg.png%3Fcredential%3DyqXZFxpELC7KVnFOS48ylbz2pIh7yKj8%26expires%3D1769871599%26allow_ip%3D%26allow_referer%3D%26signature%3DaUIKp8NDXWZvy7qQFdlOMhS2eAI%253D)

## 진행 단계 간단 요약 정리 from Naver Blog
1. DispatcherServlet이 가장 먼저 요청을 받습니다.
2. DispatcherServlet은 요청을 HandlerMapping에 전달합니다. HandlerMapping은 요청 URL을 보고 요청을 처리할 적절한 Controller를 선택하여 이를 Handler와 함께 반환 합니다.
3. DispatcherServlet은 비즈니스 로직을 실행하는 작업을 HandlerAdapter에 전달합니다.
4. HandlerAdapter가 Controller의 비즈니스 로직을 호출합니다.
5. Controller는 비즈니스 로직을 실행하고 처리 결과를 Model에 설정합니다. 그리고 HandlerAdapter에 결과를 보여줄 적절한 View(i.e. html 형식의 템플릿)의 이름을 DispatcherServlet에 반환합니다.
6. DispatcherServlet은 View 이름으로부터 실제로 사용할 View 를 선택하는 작업을 ViewResolver에 전달합니다. ViewResolver는 View 이름과 매핑되는 View를 반환합니다.
7. DispatcherServlet 반환된 View에 렌더링 프로세스를 전달합니다.
8. View는 Model의 데이터를 렌더링하고 응답을 반환합니다.
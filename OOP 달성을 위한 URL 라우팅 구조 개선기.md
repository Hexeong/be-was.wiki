# OOP 달성을 위한 URL 라우팅 구조 개선기

## 들어가며: 웹 서버를 직접 만들면서 마주친 고민

Softeer 부트캠프에서 Java로 웹 서버(be-was)를 직접 구현하는 과제를 진행했습니다. 단순히 HTTP 요청을 받고 응답을 돌려주는 것을 넘어서, **설계가 좋은 코드**를 작성해야 한다는 것이 목표였습니다.

처음에는 큰 고민 없이 "URL이 `/user`면 UserRouter로 보내면 되지 않나?" 싶었습니다. 그런데 기능을 하나씩 추가할 때마다 반복적으로 같은 파일을 열어 수정하게 됐고, "이 구조는 뭔가 잘못됐다"는 의심이 커져갔습니다.

이 글은 그 의심에서 시작해 **Enum 하드코딩 → 함수형 인터페이스 → Reflection + 어노테이션** 기반의 Spring 스타일 라우팅에 이르기까지, URL 라우팅 구조를 세 번에 걸쳐 개선한 과정을 기록한 것입니다.

---

## 1단계: 일단 동작하게 만들기 — Enum 기반 라우팅

### 처음 구조

웹 서버를 처음 짤 때는 "일단 돌아가는 것"이 목표였습니다. URL 경로와 처리 로직을 연결하는 가장 단순한 방법은 Enum이었습니다.

```java
// TotalRouteMapping.java
public enum TotalRouteMapping {
    USER("/user", new UserRouter());  // 구현체를 직접 등록

    public static boolean route(OutputStream out, TotalHttpMessage totalHttpMessage) {
        Arrays.stream(values())
              .filter(mapping -> pathUrl.startsWith(mapping.basePath))
              .anyMatch(mapping -> mapping.router.route(out, totalHttpMessage));
    }
}
```

`UserRouter` 내부에는 또 다른 Enum(`UserPath`)이 있어서, 각 세부 URL과 처리 로직(람다)을 연결했습니다.

```java
// UserRouter 내부 Enum
private enum UserPath {
    CREATE("/user/create", RequestMethod.GET, (out, msg) -> {
        // DB 저장 + 응답 write가 람다 안에 직접 존재
        User user = new User(...);
        Database.addUser(user);
        ResponseHeaderWriter.getInstance().writeHeader(dos, ...);
    });
}
```

### 문제를 느끼다

회원 로그인 기능을 추가할 때 처음 문제를 실감했습니다. `/user/login`을 처리하려면:

1. `UserPath` Enum에 `LOGIN` 멤버를 추가하고
2. 람다 안에 로그인 로직을 직접 작성해야 했습니다

새 URL을 추가할 때마다 **기존 역할이 있는 파일을 열어서 수정**해야 한다는 것, 그리고 비즈니스 로직과 라우팅 코드가 한 곳에 뒤섞여 있다는 것이 점점 거슬리기 시작했습니다.

**핵심 문제**: OCP(Open-Closed Principle) 위배. 확장(새 URL 추가)을 위해 기존 코드(TotalRouteMapping, UserPath)를 매번 수정해야 합니다.

---

## 2단계: 비즈니스 로직은 분리했지만 — 함수형 인터페이스 도입

### 개선 시도

Enum 내부에 로직이 박혀있는 구조는 분명히 나빴습니다. 그래서 `Business` 함수형 인터페이스와 `UserBusinessLogic` 클래스를 도입해 비즈니스 로직을 라우터 밖으로 꺼냈습니다. HTTP Body 파싱도 `ArgumentResolver` 인터페이스로 분리했습니다.

```java
// UserRouter.java
public UserRouter() {
    UserBusinessLogic logic = new UserBusinessLogic();
    addRoute(RequestMethod.POST, "/user/create", logic::createUser, FormDataResolver.getInstance());
    addRoute(RequestMethod.POST, "/user/login",  logic::login,      FormDataResolver.getInstance());
}

@Override
public boolean route(OutputStream out, TotalHttpMessage message) {
    String key = message.line().getMethod().name() + " " + message.line().getPathUrl();
    if (businessMap.containsKey(key)) {
        businessMap.get(key).execute(out, message);
        return true;
    }
    return false;
}
```

### 반쪽짜리 개선

SRP는 나아졌습니다. 비즈니스 로직이 별도 클래스로 분리되니 테스트하기도 쉬워졌고, 코드를 읽기도 편해졌습니다.

하지만 OCP 문제는 여전했습니다.

- `/user/create`를 추가하려면 `UserRouter` 생성자를 열어야 합니다
- 완전히 새로운 도메인(예: 게시판)을 위한 `BoardRouter`를 만들면, `TotalRouteMapping`을 열어서 Enum 멤버로 등록해야 합니다

2단계 구조 역시 **새 기능을 추가하려면 기존 파일을 반드시 수정해야 하는 구조**였습니다. 진짜 문제는 아직 해결되지 않은 것입니다.

---

## 3단계: OCP를 달성하다 — Reflection + 어노테이션 기반 자동 등록

### 근본 원인 파악

1단계, 2단계 모두 같은 이유로 OCP를 위배했습니다. **라우팅 등록이 특정 파일(TotalRouteMapping, UserRouter)에 집중되어 있었기 때문입니다.** 새 핸들러를 만들어도 이 파일을 열지 않으면 시스템이 그 존재를 알 수 없었습니다.

해결책은 명확했습니다. **중앙 등록 파일 없이, 핸들러 클래스 자신이 "나는 이 URL을 처리한다"고 선언하면 시스템이 런타임에 자동으로 탐색해 등록하게 만들면 됩니다.**

Spring의 `@Controller` + `@RequestMapping`이 정확히 이 방식입니다. 직접 구현해보기로 했습니다.

### 자료구조 설계

먼저 라우팅에 필요한 도메인 객체를 정의했습니다.

```java
// RouteKey: (HTTP 메서드, URL 경로) 쌍을 Map 키로 사용
public record RouteKey(RequestMethod method, String urlPath) {}

// HandlerMethod: Reflection으로 호출할 (인스턴스, 메서드) 쌍 보관
public class HandlerMethod {
    private Object handlerInstance;
    private Method handlerMethod;  // java.lang.reflect.Method
}

// HandlerMapping: RouteKey → HandlerMethod 매핑 저장소
public class HandlerMapping {
    private Map<RouteKey, HandlerMethod> mapping;
}
```

### 커스텀 어노테이션 정의

핸들러 클래스와 메서드를 마킹하기 위한 어노테이션을 만들었습니다.

```java
// 클래스 레벨: "이 클래스는 라우터다"
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
public @interface Router {}

// 메서드 레벨: "이 메서드가 이 URL + HTTP Method를 처리한다"
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface RequestMapping {
    String[] path();
    RequestMethod method() default RequestMethod.GET;
}
```

`@Retention(RetentionPolicy.RUNTIME)`이 핵심입니다. 이 설정이 없으면 어노테이션 정보가 컴파일 시 사라져 Reflection으로 읽을 수 없습니다.

### 핸들러 작성이 이렇게 단순해진다

이제 새 URL을 추가하고 싶다면 기존 파일을 건드릴 필요가 없습니다. 핸들러 클래스를 새로 만들고 어노테이션만 붙이면 됩니다.

```java
@Router
public class UserHttpHandler implements DynamicHttpHandler {

    @RequestMapping(method = RequestMethod.POST, path = "/user/create")
    public ModelAndView createUser(HttpRequest req, HttpResponse res, User user) { ... }

    @RequestMapping(method = RequestMethod.POST, path = "/user/login")
    public ModelAndView login(HttpRequest req, HttpResponse res, User user) { ... }
}

@Router
public class DynamicPageHttpHandler implements DynamicHttpHandler {

    @RequestMapping(method = RequestMethod.GET, path = {"/", "/index.html"})
    public ModelAndView indexPage(HttpRequest req) { ... }
}
```

### ApplicationContext: 런타임 자동 탐색 및 등록

핵심은 `ApplicationContext`입니다. 서버 시작 시점에 지정된 패키지를 스캔하여 `@Router`가 붙은 클래스를 모두 찾아 `HandlerMapping`에 자동 등록합니다.

```java
public ApplicationContext() {
    // @Router 붙은 클래스 자동 수집
    this.handlerList = scanPackage("handler.impl",
        clazz -> clazz.isAnnotationPresent(Router.class));

    // HandlerAdapter, Interceptor, ArgumentResolver도 인터페이스 기준으로 자동 수집
    this.adapterList          = scanPackage("handler.adapter",    clazz -> HandlerAdapter.class.isAssignableFrom(clazz), this);
    this.interceptorList      = scanPackage("interceptor",        clazz -> Interceptor.class.isAssignableFrom(clazz));
    this.argumentResolverList = scanPackage("resolver.argument",  clazz -> ArgumentResolver.class.isAssignableFrom(clazz));

    initMapping();  // @RequestMapping 읽어 HandlerMapping 자동 등록
}

private void initMapping() {
    for (Object handler : this.handlerList) {
        for (Method method : handler.getClass().getDeclaredMethods()) {
            if (method.isAnnotationPresent(RequestMapping.class)) {
                RequestMapping rm = method.getAnnotation(RequestMapping.class);
                for (String pathUrl : rm.path()) {
                    mapping.addMapping(
                        new RouteKey(rm.method(), pathUrl),
                        new HandlerMethod(handler, method)
                    );
                }
            }
        }
    }
}
```

패키지 스캔은 `ClassLoader.getResources()`로 `.class` 파일을 탐색하고, `Class.forName()`으로 로드 후 조건(어노테이션 유무, 인터페이스 구현 여부)을 통과하면 기본 생성자로 인스턴스화해 수집하는 방식입니다.

### Reflection으로 파라미터 자동 주입

핸들러 메서드를 호출할 때, `HttpRequestHandlerAdapter`가 메서드 파라미터 타입을 분석해 적절한 값을 자동으로 주입합니다.

```java
@Override
public ModelAndView handle(HttpRequest req, HttpResponse res, Object handler) {
    HandlerMethod hm = (HandlerMethod) handler;
    Object instance = hm.getHandlerInstance();
    Method method = hm.getHandlerMethod();
    Parameter[] parameters = method.getParameters();
    Object[] args = new Object[parameters.length];

    for (int i = 0; i < parameters.length; i++) {
        if (paramType == HttpRequest.class)       args[i] = req;
        else if (paramType == HttpResponse.class) args[i] = res;
        else                                      args[i] = resolveArgument(parameter, req);
        // ArgumentResolver 체인을 순회하며 적절한 resolver 선택
    }

    return (ModelAndView) method.invoke(instance, args);  // Reflection으로 호출
}
```

### 구 라우팅 코드의 전면 삭제

ApplicationContext 기반으로 이행이 완료되자, 기존의 라우팅 관련 클래스들을 모두 삭제할 수 있었습니다.

| 삭제된 클래스 | 대체 |
|---|---|
| `routing/TotalRouteMapping.java` | ApplicationContext |
| `routing/user/UserRouter.java` | `@Router` Handler 클래스 |
| `routing/DomainRouter.java` | 불필요 |
| `routing/DefaultRouter.java` | 불필요 |
| `business/BusinessHandler.java` | Dispatcher |
| `business/UserBusinessLogic.java` | Handler 메서드 내부 |
| `business/IndexBusinessLogic.java` | DynamicPageHttpHandler |

코드가 줄어든다는 것은 구조가 명확해졌다는 신호입니다.

---

## 4단계: 세밀한 개선 — 405 vs 404 구분

### 또 다른 문제

3단계 구조에서 `HandlerMapping`은 `Map<RouteKey, HandlerMethod>` 단층 구조였습니다. `RouteKey`는 (HTTP 메서드 + URL 경로) 쌍이므로, URL은 맞지만 HTTP 메서드만 다른 경우(예: GET만 지원하는데 POST 요청이 온 경우)도 단순히 `null`을 반환하며 404로 처리됐습니다.

이 경우 정확한 응답 코드는 **405 Method Not Allowed**입니다.

### 이중 Map 구조로 해결

`Map<RouteKey, HandlerMethod>`를 `Map<String(url), Map<RequestMethod, HandlerMethod>>`의 이중 구조로 변경했습니다.

```java
private Map<String, Map<RequestMethod, HandlerMethod>> mapping;

public HandlerMethod getHandler(RouteKey key) {
    Map<RequestMethod, HandlerMethod> methodMap = mapping.getOrDefault(key.urlPath(), null);

    if (methodMap == null)
        return null; // URL 자체가 등록되지 않음 → 404

    HandlerMethod handler = methodMap.getOrDefault(key.method(), null);

    if (handler == null)
        throw new CustomException(ErrorCode.METHOD_NOT_ALLOWED); // URL은 있지만 메서드가 없음 → 405

    return handler;
}
```

URL 존재 여부를 먼저 확인하고, 그 다음 메서드 존재 여부를 확인함으로써 두 케이스를 명확히 분리했습니다.

---

## 최종 비교: 무엇이 달라졌나

| 항목 | 1단계 (Enum) | 2단계 (함수형) | 3단계 (Reflection) |
|---|---|---|---|
| URL 등록 방식 | Enum 멤버 하드코딩 | 생성자에서 직접 put | `@RequestMapping` 어노테이션 |
| 새 URL 추가 시 | `TotalRouteMapping` 수정 | `UserRouter` 수정 | 메서드에 `@RequestMapping`만 추가 |
| 새 Router 추가 시 | `TotalRouteMapping` 수정 | `TotalRouteMapping` 수정 | `@Router` 클래스 추가만으로 완성 |
| OCP 준수 | ✗ | ✗ | ✓ |
| 비즈니스 로직 분리 | ✗ (Enum 람다 내) | ✓ (별도 클래스) | ✓ (Handler 메서드) |
| 파라미터 자동 주입 | ✗ | 부분적 | ✓ (ArgumentResolver 체인) |
| 405 구분 | ✗ | ✗ | ✓ (4단계 이후) |

---

## 마치며: 직접 구현해보며 얻은 것

이번 작업에서 가장 인상 깊었던 것은 **OCP가 추상적인 원칙이 아니라는 것**을 직접 체감한 것입니다.

1단계와 2단계에서 새 기능을 추가할 때마다 반복적으로 같은 파일을 열어야 했던 피로감이, 결국 "이 구조를 어떻게 바꿔야 하지?"를 진지하게 고민하게 만들었습니다. 그리고 그 고민의 끝에서 어노테이션과 Reflection이라는 도구를 만났습니다.

Spring의 `@Controller`와 `@RequestMapping`이 내부적으로 어떻게 동작하는지, 왜 그런 설계를 선택했는지를 **직접 구현하면서** 이해할 수 있었습니다. 단순히 프레임워크를 쓰는 것과 그 원리를 아는 것 사이의 간극이 좁혀지는 경험이었습니다.

좋은 설계는 처음부터 완성되지 않습니다. 불편함을 기록하고, 그 불편함의 원인을 파고들고, 작은 단계로 개선을 반복하는 것이 결국 좋은 코드로 이어진다는 것을 이번 과정에서 다시 한번 확인했습니다.

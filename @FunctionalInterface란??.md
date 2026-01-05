# @FunctionalInterface
- 해당 어노테이션은 해당 인터페이스에 추상 메서드가 1개만 존재함을 보장하는 어노테이션으로, 컴파일러가 자바 앱을 실행할 때 해당 어노테이션이 달린 인터페이스에 대해 검사한다.

## 해당 방식이 필요한 이유
- 자바로 앱을 구현하다 보면 클래스 전체가 아닌 클래스의 특정 함수를 참조해야 하는 상황이 존재한다.
- 이때 함수형 인터페이스를 사용하게 될 경우 다음과 같이 구현함으로써 함수만을 참조할 수 있다.
```java
@FunctionalInterface
public interface Business {
    void execute(OutputStream out, TotalHttpMessage message);
}

// 개발자 코드 상
private final Map<String, Business> businessMap = new HashMap<>();
businessMap.put("POST /user/create", logic::createUser);
```
- 실제 내부 동작은 컴파일러가 참조한 함수와 함수형 인터페이스의 추상 메서드의 매개변수와 return값이 같음을 확인한 후, 같다면 익명 클래스/람다를 생성하여 내부적으로 동작한다.
- 코드 상으로는 익명 클래스처럼 동작하는 것으로 보이지만, 실제로는 바이트코드 레벨에서 다르다. Java 7까지는 익명 클래스를 썻지만, Java 8부터는 람다를 사용한다.
```java
// 실제 런타임에 일어나는 일 (의사 코드):
businessMap.put("POST /user/create", new Business() {
    @Override
    public void execute(OutputStream out, TotalHttpMessage message) {
        // execute가 호출되면, 연결해둔 logic의 메서드를 대신 호출해준다.
        logic.createUser(out, message);
    }
});
```
- 만약 인터페이스를 따로 만들기 싫다면 제네릭 함수형 인터페이스인 `java.util.function.BiConsumer`를 쓸 수 있다.
- 해당 제네릭 함수형 인터페이스는 매개변수를 다르게 가져갈 수 있기 때문에 해당 부분에서 장점이 존재한다.

## 컴파일 타임에 익명 클래스로 바이트 코드를 바꿀 수 있는 이유는?
- 런타임에 동작하는 `Reflection API`와는 달리, 람다와 메서드 참조는 훨씬 효율적이고 안전한 `invokedynamic` (인보크다이나믹) 이라는 기술을 사용합니다.
- 자세한 동작은 다음과 같다.
  1. 컴파일러, javac는 익명 클래스 파일을 바로 만들지 않고 검증과 마킹을 진행한다.
     - 검증 : 해당 인터페이스의 추상 메서드가 1개인지, 추상 메서드와 구현체가 매개변수와 전달 타입이 같은지 검증한다.
     - 마킹 : 검증이 끝나면 컴파일러가 그 자리에 `invokedynamic` 바이트코드 명령어를 삽입한다.
  2. 런타임에 JVM이 invokedynamic 문자를 만나는 순간, JDK 라이브러리에서 `LambdaMetafactory`를 통해 메모리 상에서 즉석으로 가벼운 클래스를 구현한다.
  3. 생성된 객체 내부에는 logic.createUser를 가리키는 MethodHandle(C++ 포인터와 유사한 개념)이 심어진다.
  4. 한 번 만들어진 이 연결 정보는 JVM 내부에 캐싱됩니다. 두 번째 호출부터는 공장을 거치지 않고 바로 해당 메서드로 점프하여 호출한다.

## 함수형 인터페이스의 단점
1. 일반 메서드의 경우에는 디버깅의 위치가 잘 찍히지만, 람다식의 경우 런타임에 임의의 이름으로 생성되는 방식으로 동작하기에 예외가 발생하는 위치를 특정하기 힘들다.
2. 함수형 인터페이스는 애초에 Checked Exception을 던지도록 설계되지 않았다. 표준 함수형 인터페이스는 예외를 던지는 시그니처가 없어서, 강제로 try-catch로 감싸거나 런타임 예외로 포장해야 하는 불편함이 있다.
3. 또한, Capturing Lambda 문제가 발생해 람다가 공유 변수를 참조한다면 람다가 생성될 때마다 힙 메모리를 할당 받는 추가 과정이 필요해진다.

# 그럼에도 불구하고 해당 웹서버 구현 프로젝트에 넣은 이유
위와 같은 단점에도 불구하고, 본 웹 서버 프로젝트에 함수형 인터페이스 기반의 라우팅을 적용한 이유는 다음과 같다.
1. 성능 개선 (O(1) 조회): 기존 Enum 등을 활용한 순차 조회(O(n)) 방식 대신, Map<String, Business> 구조를 채택하여 URL 경로를 키(Key)로 사용하는 **평균 O(1)**의 검색 속도를 확보했다.
2. Capturing Lambda 문제 없음: 등록되는 비즈니스 로직(logic::createUser)들은 상태를 가지지 않는 싱글톤 빈의 메서드이거나 순수 함수에 가깝다. 외부 변수를 캡처하지 않으므로(Non-capturing), 객체 생성 비용이 거의 없는 효율적인 구조다.
3. 유지보수성 (SRP): 라우팅 정보(Router)와 실제 비즈니스 로직(Business Logic)을 명확히 분리하여 **단일 책임 원칙(SRP)**을 준수했다.
4. 디버깅 영향 최소화: 비즈니스 로직 호출 단계가 콜 스택의 최상단에 위치하며 더 깊게 래핑되지 않으므로, 디버깅 시의 불편함이 크지 않다고 판단했다.
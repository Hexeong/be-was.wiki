# Thread와 Runnable

Thread와 Runnable은 자바에서 스레드를 생성하고 실행하는 두 가지 기본적인 방법이다. "작업의 주체(Thread)"와 "수행할 작업(Runnable)"을 분리하는 것이 핵심입니다.

### 1. 차이점 정리 by AI

| 구분 | Thread 클래스 상속 (`extends Thread`) | Runnable 인터페이스 구현 (`implements Runnable`) |
| --- | --- | --- |
| **구현 방법** | `run()` 메서드를 오버라이딩하여 사용 | `run()` 추상 메서드를 구현하여 `Thread` 생성자에 주입 |
| **확장성** | 자바는 다중 상속이 불가능하므로 **다른 클래스 상속 불가** | 인터페이스이므로 **다른 클래스를 상속받으면서 구현 가능** |
| **결합도** | 작업(Job)과 실행기(Executor)가 강하게 결합됨 | 작업과 실행기가 분리되어 유연한 설계 가능 |
| **권장 여부** | 일반적으로 권장하지 않음 | **권장됨** (재사용성 및 객체지향적 설계 유리) |

### 2. 코드 예시

```java
// Runnable 구현 (권장)
Runnable task = () -> System.out.println("작업 실행됨");
Thread thread = new Thread(task);
thread.start();

```

---

# Thread만 사용했을 때 발생 가능한 문제는?

스레드 풀(Thread Pool) 없이 필요할 때마다 `new Thread().start()`로 스레드를 직접 생성하여 사용할 경우 다음과 같은 시스템 문제가 발생할 수 있다.

1. **생성 비용 과다 (High Overhead)**
   - 스레드 생성은 OS 메모리 할당, 커널 리소스 사용 등 비용이 매우 비싼 작업이다. 요청마다 생성하면 응답 속도가 저하된다.


2. **컨텍스트 스위칭(Context Switching) 비용 증가**
   - CPU 코어 수보다 훨씬 많은 스레드가 생성되면, CPU가 작업을 번갈아 수행하기 위해 문맥 교환을 하는 비용이 실제 작업 처리 시간보다 커지는 `오버헤드`가 발생한다.


3. **메모리 부족 (OOM: Out Of Memory)**
   - 생성되는 스레드 개수에 제한이 없으므로, 요청이 폭증할 경우 스택(Stack) 메모리가 고갈되어 `java.lang.OutOfMemoryError`가 발생하고 서버가 다운될 수 있다.


4. **스레드 관리의 어려움**
   - 스레드의 재사용이 불가능하고, 작업이 끝난 스레드를 수거(GC)해야 하는 부담이 생긴다.



---

# `java.util.Concurrent` 패키지란?

JDK 1.5부터 추가된 패키지로, 멀티스레드 프로그래밍을 더 쉽고 안전하며 효율적으로 할 수 있도록 돕는 유틸리티들을 제공한다. `synchronized` 키워드를 직접 사용하는 것보다 고수준의 API를 제공한다.

### 주요 구성 요소

1. **Executor Framework (실행 프레임워크)**
   - `ExecutorService`, `ThreadPoolExecutor` 등을 통해 스레드 풀 생성, 작업 스케줄링, 생명주기 관리를 담당합니다.


2. **Concurrent Collections (동시성 컬렉션)**
   - `ConcurrentHashMap`, `CopyOnWriteArrayList`, `BlockingQueue` 등.
   - 스레드 안전(Thread-Safe)하면서도 `synchronized`보다 성능이 뛰어난 자료구조를 제공합니다.


3. **Synchronizers (동기화 도구)**
   - `Semaphore` (허용된 수만큼 접근), `CountDownLatch` (다른 스레드 작업 완료 대기), `CyclicBarrier` 등 스레드 간의 흐름을 제어합니다.


4. **Atomic Variables (원자적 변수)**
   - `AtomicInteger`, `AtomicLong` 등.
   - Lock 없이(Non-blocking) CAS(Compare-And-Swap) 알고리즘을 사용하여 동기화 문제를 해결합니다.



---

## Thread Pool 설정 방법

실무에서는 `Executors.newFixedThreadPool()` 같은 팩토리 메서드보다는, **`ThreadPoolExecutor`를 직접 생성**하여 파라미터를 세밀하게 조정하는 것이 권장된다. (팩토리 메서드는 대기열(Queue)이 무제한이라 OOM 위험이 있기 때문이다.)

### 1. `ThreadPoolExecutor` 주요 파라미터

```java
ThreadPoolExecutor executor = new ThreadPoolExecutor(
    int corePoolSize,    // 1. 기본 스레드 수
    int maximumPoolSize, // 2. 최대 스레드 수
    long keepAliveTime,  // 3. 유휴 스레드 생존 시간
    TimeUnit unit,       // 3-1. 시간 단위
    BlockingQueue<Runnable> workQueue // 4. 작업 대기열
);

```

* **corePoolSize**: 스레드 풀이 유지할 최소 스레드 수 (유휴 상태라도 죽지 않음)
* **workQueue**: 모든 core 스레드가 작업 중일 때, 들어온 작업이 대기하는 큐
* **maximumPoolSize**: 큐까지 가득 찼을 때, 확장 가능한 최대 스레드 수
* **Handler (RejectedExecutionHandler)**: Max 스레드와 큐까지 꽉 찼을 때 추가 요청을 어떻게 처리할지 결정 (예: 예외 발생, 요청 버림 등).

### 2. 적정 스레드 수 산정 가이드

서버의 성격에 따라 설정값이 달라집니다.

* **CPU 집약적 작업 (CPU Bound)**: 연산 위주의 작업
* 권장: **CPU 코어 수 + 1**
* 이유: 컨텍스트 스위칭을 최소화하기 위함입니다.


* **I/O 집약적 작업 (I/O Bound)**: DB 쿼리, 외부 API 호출 등 대기 시간이 긴 작업
* 권장: **CPU 코어 수 * 2 (또는 그 이상)**
* 이유: CPU가 놀지 않도록 대기 시간 동안 다른 스레드를 실행해야 하기 때문입니다.

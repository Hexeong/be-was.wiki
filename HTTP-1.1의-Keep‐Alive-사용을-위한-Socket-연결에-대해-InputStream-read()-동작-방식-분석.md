# HTTP/1.1의 Keep-Alive란?
- 현재 네트워크에서의 OSI 7계층 속, HTTP는 Application 계층에 속하는 프로토콜이다.
- 이때 HTTP말고도 TCP에도 Keep-Alive 기능이 존재하는데 이것과는 다른 목적을 갖고 있다.
  - `TCP의 Keep-Alive`는 Server 쪽에서 해당 세션이 살아있는지 검증을 하기 위해 prob 세그먼트를 전송하여 ack 패킷이 돌아오는지 검사한다.
- 하지만, `HTTP의 Keep-Alive`는 응답을 완료한 후에도 연결을 끊지 않고(Connection: close 헤더를 보내지 않거나 소켓을 닫지 않음) 열어두어, 동일한 클라이언트의 후속 요청을 처리할 수 있도록 유지하는 방식이다.
  - 즉, 연결이 설정한 시간동안 유지되어 연결 생성/종료 과정에서의 핸드쉐이크 과정을 없애주어 성능을 높이는 방식이다.

# java.net.Socket의 동작 방식
- Clinet와 Server간 연결 상태에 대해 저장되는 객체로, 실제로는 HTTP와 TCP를 연결해주는 문의 일종이다.
- HTTP 메세지 송신/수신을 개발자의 코드로써 작성하면 Socket 객체를 통해 OS 커널이 실제 TCP 프로토콜의 복잡한 동작을 처리합니다.
  - Socket 클래스의 멤버 변수는 다음과 같다.
    ```java
    public class Socket implements java.io.Closeable {
    /**
    * Various states of this socket.
      */
      private boolean created = false;
      private boolean bound = false;
      private boolean connected = false;
      private boolean closed = false;
      private Object closeLock = new Object();
      private boolean shutIn = false;
      private boolean shutOut = false;

    /**
    * The implementation of this Socket.
      */
      SocketImpl impl;

    /**
    * Socket input/output streams
      */
      private volatile InputStream in;
      private volatile OutputStream out;
      private static final VarHandle IN, OUT;
      static {
        try {
          MethodHandles.Lookup l = MethodHandles.lookup();
          IN = l.findVarHandle(Socket.class, "in", InputStream.class);
          OUT = l.findVarHandle(Socket.class, "out", OutputStream.class);
        } catch (Exception e) {
          throw new InternalError(e);
        }
      }

    /**
    * Creates an unconnected Socket.
    * <p>
    * If the application has specified a client socket implementation
    * factory, that factory's {@code createSocketImpl} method is called to
    * create the actual socket implementation. Otherwise a system-default
    * socket implementation is created.
    *
    * @since   1.1
    * @revised 1.4
      */
      public Socket() {
      setImpl();
      }
    }
    ```
- TCP 연결에서는 `파일 디스크립터`를 사용하여 각 연결에 대해 구분을 하게 되는데, 여기서 InputStream과 OutputStream이 해당 파일디스크립터로 등록되어 stream에 read/write 함으로써 메세지 수신/송신이 가능해진다.
- 때문에 개발자 코드에서 TCP 연결을 끊기 위해서는 해당 Stream을 닫음으로써 제어가 가능하다.

# 그럼 InputStream에 들어온 각 HTTP 요청을 이전 요청과 어떻게 구분하나?

> 핵심: TCP InputStream은 데이터가 끊임없이 이어지는 파이프와 같다. 따라서 요청 사이에 특수 문자(EOF 등)를 넣어 물리적으로 구분하는 것이 아니라, 약속된 '구조'와 '길이'를 통해 논리적으로 구분한다.

1. 헤더와 바디의 경계: CRLF (\r\n)
- HTTP 메시지의 첫 번째 구분점은 **빈 줄(Blank Line)**이다. 
- InputStream을 1바이트씩 읽으면서 \r\n이 연속으로 두 번(\r\n\r\n) 나타나는 지점을 찾는다. 
- 이 지점이 바로 헤더(Metadata)가 끝나고 바디(Payload)가 시작되는 경계선이다.

2. 요청과 요청의 경계: Content-Length 
- 헤더가 끝난 직후부터는 **바디(Body)**를 읽어야 한다. 이때, 어디까지 읽어야 하는지는 헤더에 명시된 Content-Length 값이 결정한다.
- 구분 로직:
  - 헤더에서 Content-Length: 100을 읽는다. 
  - \r\n\r\n 이후부터 정확히 100바이트를 읽는다. 
  - 100번째 바이트를 읽는 순간, 현재 요청(Request A)은 끝난 것으로 간주한다.
  - **바로 그 다음 바이트(101번째)부터가 다음 요청(Request B)의 시작(Start Line)**이 된다.

# 그럼 개발자 코드로써 HTTP의 Keep-Alive를 사용해 구현하려면?
- 기존 코드는 try-with-resources 구문을 사용해 AutoClosable 인터페이스를 상속하는 InputStream과 OutputStream을 닫아 연결을 종료한다.
  - 그럼 RequestHandler에서 Stream을 닫지 않고, while(true)로써 read를 호출하면 I/O Block에 들어가 연결을 끊지 않을 것이라고 생각을 했다.
    - 적용 전, 모든 요청에 대해 새로 연결을 생성/소멸하며 
      ```aiignore
      17:04:51.178 [INFO ] [main] [webserver.WebServer] - Web Application Server started 8080 port.
      17:04:59.169 [DEBUG] [pool-1-thread-2] [w.handler.request.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 57614
      17:04:59.169 [DEBUG] [pool-1-thread-1] [w.handler.request.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 57613
      17:04:59.191 [DEBUG] [pool-1-thread-1] [w.handler.request.RequestHandler] - method: GET
      
      url_path: /index.html
      
      headers: {sec-fetch-mode=: navigate, sec-fetch-site=: none, accept-language=: ko-KR,ko;q=0.9, sec-fetch-user=: ?1, accept=: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.7, sec-ch-ua=: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24", sec-ch-ua-mobile=: ?0, sec-ch-ua-platform=: "macOS", host=: localhost:8080, upgrade-insecure-requests=: 1, connection=: keep-alive, cache-control=: max-age=0, accept-encoding=: gzip, deflate, br, zstd, user-agent=: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36, sec-fetch-dest=: document}
      
      body: HttpBody[bodyText=]
      
      17:04:59.211 [DEBUG] [pool-1-thread-2] [w.handler.request.RequestHandler] - method: GET
      
      url_path: /reset.css
      
      headers: {sec-fetch-mode=: no-cors, referer=: http://localhost:8080/index.html, sec-fetch-site=: same-origin, accept-language=: ko-KR,ko;q=0.9, accept=: text/css,*/*;q=0.1, sec-ch-ua=: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24", sec-ch-ua-mobile=: ?0, sec-ch-ua-platform=: "macOS", host=: localhost:8080, connection=: keep-alive, accept-encoding=: gzip, deflate, br, zstd, user-agent=: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36, sec-fetch-dest=: style}
      
      body: HttpBody[bodyText=]
      
      17:04:59.212 [DEBUG] [pool-1-thread-3] [w.handler.request.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 57615
      17:04:59.213 [DEBUG] [pool-1-thread-4] [w.handler.request.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 57616
      17:04:59.213 [DEBUG] [pool-1-thread-4] [w.handler.request.RequestHandler] - method: GET
      
      url_path: /main.css
      
      headers: {sec-fetch-mode=: no-cors, referer=: http://localhost:8080/index.html, sec-fetch-site=: same-origin, accept-language=: ko-KR,ko;q=0.9, accept=: text/css,*/*;q=0.1, sec-ch-ua=: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24", sec-ch-ua-mobile=: ?0, sec-ch-ua-platform=: "macOS", host=: localhost:8080, connection=: keep-alive, accept-encoding=: gzip, deflate, br, zstd, user-agent=: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36, sec-fetch-dest=: style}
      
      body: HttpBody[bodyText=]
      
      17:04:59.213 [DEBUG] [pool-1-thread-3] [w.handler.request.RequestHandler] - method: GET
      
      url_path: /global.css
      
      headers: {sec-fetch-mode=: no-cors, referer=: http://localhost:8080/index.html, sec-fetch-site=: same-origin, accept-language=: ko-KR,ko;q=0.9, accept=: text/css,*/*;q=0.1, sec-ch-ua=: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24", sec-ch-ua-mobile=: ?0, sec-ch-ua-platform=: "macOS", host=: localhost:8080, connection=: keep-alive, accept-encoding=: gzip, deflate, br, zstd, user-agent=: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36, sec-fetch-dest=: style}
      
      body: HttpBody[bodyText=]
      
      17:04:59.213 [DEBUG] [pool-1-thread-5] [w.handler.request.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 57617
      17:04:59.214 [DEBUG] [pool-1-thread-6] [w.handler.request.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 57618
      17:04:59.214 [DEBUG] [pool-1-thread-5] [w.handler.request.RequestHandler] - method: GET
      
      url_path: /img/signiture.svg
      
      headers: {sec-fetch-mode=: no-cors, referer=: http://localhost:8080/index.html, sec-fetch-site=: same-origin, accept-language=: ko-KR,ko;q=0.9, accept=: image/avif,image/webp,image/apng,image/svg+xml,image/*,*/*;q=0.8, sec-ch-ua=: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24", sec-ch-ua-mobile=: ?0, sec-ch-ua-platform=: "macOS", host=: localhost:8080, connection=: keep-alive, accept-encoding=: gzip, deflate, br, zstd, user-agent=: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36, sec-fetch-dest=: image}
      
      body: HttpBody[bodyText=]
      
      17:04:59.214 [DEBUG] [pool-1-thread-7] [w.handler.request.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 57619
      17:04:59.214 [DEBUG] [pool-1-thread-6] [w.handler.request.RequestHandler] - method: GET
      
      url_path: /img/like.svg
      
      headers: {sec-fetch-mode=: no-cors, referer=: http://localhost:8080/index.html, sec-fetch-site=: same-origin, accept-language=: ko-KR,ko;q=0.9, accept=: image/avif,image/webp,image/apng,image/svg+xml,image/*,*/*;q=0.8, sec-ch-ua=: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24", sec-ch-ua-mobile=: ?0, sec-ch-ua-platform=: "macOS", host=: localhost:8080, connection=: keep-alive, accept-encoding=: gzip, deflate, br, zstd, user-agent=: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36, sec-fetch-dest=: image}
      
      body: HttpBody[bodyText=]
      
      17:04:59.214 [DEBUG] [pool-1-thread-8] [w.handler.request.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 57620
      17:04:59.214 [DEBUG] [pool-1-thread-7] [w.handler.request.RequestHandler] - method: GET
      
      url_path: /img/comment.svg
      
      headers: {sec-fetch-mode=: no-cors, referer=: http://localhost:8080/index.html, sec-fetch-site=: same-origin, accept-language=: ko-KR,ko;q=0.9, accept=: image/avif,image/webp,image/apng,image/svg+xml,image/*,*/*;q=0.8, sec-ch-ua=: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24", sec-ch-ua-mobile=: ?0, sec-ch-ua-platform=: "macOS", host=: localhost:8080, connection=: keep-alive, accept-encoding=: gzip, deflate, br, zstd, user-agent=: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36, sec-fetch-dest=: image}
      
      body: HttpBody[bodyText=]
      
      17:04:59.214 [DEBUG] [pool-1-thread-8] [w.handler.request.RequestHandler] - method: GET
      
      url_path: /img/bookMark.svg
      
      headers: {sec-fetch-mode=: no-cors, referer=: http://localhost:8080/index.html, sec-fetch-site=: same-origin, accept-language=: ko-KR,ko;q=0.9, accept=: image/avif,image/webp,image/apng,image/svg+xml,image/*,*/*;q=0.8, sec-ch-ua=: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24", sec-ch-ua-mobile=: ?0, sec-ch-ua-platform=: "macOS", host=: localhost:8080, connection=: keep-alive, accept-encoding=: gzip, deflate, br, zstd, user-agent=: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36, sec-fetch-dest=: image}
      
      body: HttpBody[bodyText=]
      
      17:04:59.217 [DEBUG] [pool-1-thread-9] [w.handler.request.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 57621
      17:04:59.217 [DEBUG] [pool-1-thread-9] [w.handler.request.RequestHandler] - method: GET
      
      url_path: /img/ci_chevron-left.svg
      
      headers: {sec-fetch-mode=: no-cors, referer=: http://localhost:8080/index.html, sec-fetch-site=: same-origin, accept-language=: ko-KR,ko;q=0.9, accept=: image/avif,image/webp,image/apng,image/svg+xml,image/*,*/*;q=0.8, sec-ch-ua=: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24", sec-ch-ua-mobile=: ?0, sec-ch-ua-platform=: "macOS", host=: localhost:8080, connection=: keep-alive, accept-encoding=: gzip, deflate, br, zstd, user-agent=: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36, sec-fetch-dest=: image}
      
      body: HttpBody[bodyText=]
      
      17:04:59.217 [DEBUG] [pool-1-thread-10] [w.handler.request.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 57622
      17:04:59.218 [DEBUG] [pool-1-thread-10] [w.handler.request.RequestHandler] - method: GET
      
      url_path: /img/ci_chevron-right.svg
      
      headers: {sec-fetch-mode=: no-cors, referer=: http://localhost:8080/index.html, sec-fetch-site=: same-origin, accept-language=: ko-KR,ko;q=0.9, accept=: image/avif,image/webp,image/apng,image/svg+xml,image/*,*/*;q=0.8, sec-ch-ua=: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24", sec-ch-ua-mobile=: ?0, sec-ch-ua-platform=: "macOS", host=: localhost:8080, connection=: keep-alive, accept-encoding=: gzip, deflate, br, zstd, user-agent=: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36, sec-fetch-dest=: image}
      
      body: HttpBody[bodyText=]
      
      17:04:59.239 [DEBUG] [pool-1-thread-11] [w.handler.request.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 57623
      17:04:59.240 [DEBUG] [pool-1-thread-11] [w.handler.request.RequestHandler] - method: GET
      
      url_path: /favicon.ico
      
      headers: {sec-fetch-mode=: no-cors, referer=: http://localhost:8080/index.html, sec-fetch-site=: same-origin, accept-language=: ko-KR,ko;q=0.9, accept=: image/avif,image/webp,image/apng,image/svg+xml,image/*,*/*;q=0.8, sec-ch-ua=: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24", sec-ch-ua-mobile=: ?0, sec-ch-ua-platform=: "macOS", host=: localhost:8080, connection=: keep-alive, accept-encoding=: gzip, deflate, br, zstd, user-agent=: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36, sec-fetch-dest=: image}
      
      body: HttpBody[bodyText=]

      ```
    - 적용 후에는 Thread가 read로 인해 I/O block이 되면서, 같은 연결로 요청이 들어온 경우 새로 연결을 맺지 않고 처리함을 볼 수 있다. 
    - readTimeOut과 같은 경우에는 Client가 강제 종료로 인해 `Connection: Close`를 보내지 않을 수도 있기에 Server 자체적으로 Timeout을 설정해두어 while(true)로 계속 Thread를 점유하지 않기 위한 방어로직이다.
      ```aiignore
      17:00:57.187 [INFO ] [main] [webserver.WebServer] - Web Application Server started 8080 port.
      17:01:03.298 [DEBUG] [pool-1-thread-1] [w.handler.request.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 57581
      17:01:03.298 [DEBUG] [pool-1-thread-2] [w.handler.request.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 57582
      17:01:03.315 [DEBUG] [pool-1-thread-1] [w.handler.request.RequestHandler] - method: GET
      
      url_path: /index.html
      
      headers: {sec-fetch-mode=: navigate, sec-fetch-site=: none, accept-language=: ko-KR,ko;q=0.9, sec-fetch-user=: ?1, accept=: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.7, sec-ch-ua=: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24", sec-ch-ua-mobile=: ?0, sec-ch-ua-platform=: "macOS", host=: localhost:8080, upgrade-insecure-requests=: 1, connection=: keep-alive, cache-control=: max-age=0, accept-encoding=: gzip, deflate, br, zstd, user-agent=: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36, sec-fetch-dest=: document}
      
      body: HttpBody[bodyText=]
      
      17:01:03.334 [DEBUG] [pool-1-thread-2] [w.handler.request.RequestHandler] - method: GET
      
      url_path: /global.css
      
      headers: {sec-fetch-mode=: no-cors, referer=: http://localhost:8080/index.html, sec-fetch-site=: same-origin, accept-language=: ko-KR,ko;q=0.9, accept=: text/css,*/*;q=0.1, sec-ch-ua=: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24", sec-ch-ua-mobile=: ?0, sec-ch-ua-platform=: "macOS", host=: localhost:8080, connection=: keep-alive, accept-encoding=: gzip, deflate, br, zstd, user-agent=: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36, sec-fetch-dest=: style}
      
      body: HttpBody[bodyText=]
      
      17:01:03.334 [DEBUG] [pool-1-thread-1] [w.handler.request.RequestHandler] - method: GET
      
      url_path: /reset.css
      
      headers: {sec-fetch-mode=: no-cors, referer=: http://localhost:8080/index.html, sec-fetch-site=: same-origin, accept-language=: ko-KR,ko;q=0.9, accept=: text/css,*/*;q=0.1, sec-ch-ua=: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24", sec-ch-ua-mobile=: ?0, sec-ch-ua-platform=: "macOS", host=: localhost:8080, connection=: keep-alive, accept-encoding=: gzip, deflate, br, zstd, user-agent=: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36, sec-fetch-dest=: style}
      
      body: HttpBody[bodyText=]
      
      17:01:03.334 [DEBUG] [pool-1-thread-3] [w.handler.request.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 57583
      17:01:03.334 [DEBUG] [pool-1-thread-4] [w.handler.request.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 57584
      17:01:03.334 [DEBUG] [pool-1-thread-5] [w.handler.request.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 57585
      17:01:03.335 [DEBUG] [pool-1-thread-3] [w.handler.request.RequestHandler] - method: GET
      
      url_path: /main.css
      
      headers: {sec-fetch-mode=: no-cors, referer=: http://localhost:8080/index.html, sec-fetch-site=: same-origin, accept-language=: ko-KR,ko;q=0.9, accept=: text/css,*/*;q=0.1, sec-ch-ua=: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24", sec-ch-ua-mobile=: ?0, sec-ch-ua-platform=: "macOS", host=: localhost:8080, connection=: keep-alive, accept-encoding=: gzip, deflate, br, zstd, user-agent=: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36, sec-fetch-dest=: style}
      
      body: HttpBody[bodyText=]
      
      17:01:03.335 [DEBUG] [pool-1-thread-5] [w.handler.request.RequestHandler] - method: GET
      
      url_path: /img/like.svg
      
      headers: {sec-fetch-mode=: no-cors, referer=: http://localhost:8080/index.html, sec-fetch-site=: same-origin, accept-language=: ko-KR,ko;q=0.9, accept=: image/avif,image/webp,image/apng,image/svg+xml,image/*,*/*;q=0.8, sec-ch-ua=: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24", sec-ch-ua-mobile=: ?0, sec-ch-ua-platform=: "macOS", host=: localhost:8080, connection=: keep-alive, accept-encoding=: gzip, deflate, br, zstd, user-agent=: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36, sec-fetch-dest=: image}
      
      body: HttpBody[bodyText=]
      
      17:01:03.335 [DEBUG] [pool-1-thread-4] [w.handler.request.RequestHandler] - method: GET
      
      url_path: /img/signiture.svg
      
      headers: {sec-fetch-mode=: no-cors, referer=: http://localhost:8080/index.html, sec-fetch-site=: same-origin, accept-language=: ko-KR,ko;q=0.9, accept=: image/avif,image/webp,image/apng,image/svg+xml,image/*,*/*;q=0.8, sec-ch-ua=: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24", sec-ch-ua-mobile=: ?0, sec-ch-ua-platform=: "macOS", host=: localhost:8080, connection=: keep-alive, accept-encoding=: gzip, deflate, br, zstd, user-agent=: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36, sec-fetch-dest=: image}
      
      body: HttpBody[bodyText=]
      
      17:01:03.335 [DEBUG] [pool-1-thread-6] [w.handler.request.RequestHandler] - New Client Connect! Connected IP : /0:0:0:0:0:0:0:1, Port : 57586
      17:01:03.335 [DEBUG] [pool-1-thread-6] [w.handler.request.RequestHandler] - method: GET
      
      url_path: /img/comment.svg
      
      headers: {sec-fetch-mode=: no-cors, referer=: http://localhost:8080/index.html, sec-fetch-site=: same-origin, accept-language=: ko-KR,ko;q=0.9, accept=: image/avif,image/webp,image/apng,image/svg+xml,image/*,*/*;q=0.8, sec-ch-ua=: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24", sec-ch-ua-mobile=: ?0, sec-ch-ua-platform=: "macOS", host=: localhost:8080, connection=: keep-alive, accept-encoding=: gzip, deflate, br, zstd, user-agent=: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36, sec-fetch-dest=: image}
      
      body: HttpBody[bodyText=]
      
      17:01:03.336 [DEBUG] [pool-1-thread-2] [w.handler.request.RequestHandler] - method: GET
      
      url_path: /img/bookMark.svg
      
      headers: {sec-fetch-mode=: no-cors, referer=: http://localhost:8080/index.html, sec-fetch-site=: same-origin, accept-language=: ko-KR,ko;q=0.9, accept=: image/avif,image/webp,image/apng,image/svg+xml,image/*,*/*;q=0.8, sec-ch-ua=: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24", sec-ch-ua-mobile=: ?0, sec-ch-ua-platform=: "macOS", host=: localhost:8080, connection=: keep-alive, accept-encoding=: gzip, deflate, br, zstd, user-agent=: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36, sec-fetch-dest=: image}
      
      body: HttpBody[bodyText=]
      
      17:01:03.336 [DEBUG] [pool-1-thread-1] [w.handler.request.RequestHandler] - method: GET
      
      url_path: /img/ci_chevron-left.svg
      
      headers: {sec-fetch-mode=: no-cors, referer=: http://localhost:8080/index.html, sec-fetch-site=: same-origin, accept-language=: ko-KR,ko;q=0.9, accept=: image/avif,image/webp,image/apng,image/svg+xml,image/*,*/*;q=0.8, sec-ch-ua=: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24", sec-ch-ua-mobile=: ?0, sec-ch-ua-platform=: "macOS", host=: localhost:8080, connection=: keep-alive, accept-encoding=: gzip, deflate, br, zstd, user-agent=: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36, sec-fetch-dest=: image}
      
      body: HttpBody[bodyText=]
      
      17:01:03.337 [DEBUG] [pool-1-thread-3] [w.handler.request.RequestHandler] - method: GET
      
      url_path: /img/ci_chevron-right.svg
      
      headers: {sec-fetch-mode=: no-cors, referer=: http://localhost:8080/index.html, sec-fetch-site=: same-origin, accept-language=: ko-KR,ko;q=0.9, accept=: image/avif,image/webp,image/apng,image/svg+xml,image/*,*/*;q=0.8, sec-ch-ua=: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24", sec-ch-ua-mobile=: ?0, sec-ch-ua-platform=: "macOS", host=: localhost:8080, connection=: keep-alive, accept-encoding=: gzip, deflate, br, zstd, user-agent=: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36, sec-fetch-dest=: image}
      
      body: HttpBody[bodyText=]
      
      17:01:03.359 [DEBUG] [pool-1-thread-1] [w.handler.request.RequestHandler] - method: GET
      
      url_path: /favicon.ico
      
      headers: {sec-fetch-mode=: no-cors, referer=: http://localhost:8080/index.html, sec-fetch-site=: same-origin, accept-language=: ko-KR,ko;q=0.9, accept=: image/avif,image/webp,image/apng,image/svg+xml,image/*,*/*;q=0.8, sec-ch-ua=: "Google Chrome";v="143", "Chromium";v="143", "Not A(Brand";v="24", sec-ch-ua-mobile=: ?0, sec-ch-ua-platform=: "macOS", host=: localhost:8080, connection=: keep-alive, accept-encoding=: gzip, deflate, br, zstd, user-agent=: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36, sec-fetch-dest=: image}
      
      body: HttpBody[bodyText=]
      
      17:01:08.344 [ERROR] [pool-1-thread-4] [w.handler.request.RequestHandler] - Read timed out
      17:01:08.344 [ERROR] [pool-1-thread-6] [w.handler.request.RequestHandler] - Read timed out
      17:01:08.345 [ERROR] [pool-1-thread-3] [w.handler.request.RequestHandler] - Read timed out
      17:01:08.344 [ERROR] [pool-1-thread-2] [w.handler.request.RequestHandler] - Read timed out
      17:01:08.344 [ERROR] [pool-1-thread-5] [w.handler.request.RequestHandler] - Read timed out
      17:01:08.362 [ERROR] [pool-1-thread-1] [w.handler.request.RequestHandler] - Read timed out
      ```
      
## 부록) Thread에 대해서 while(true)로 read함으로써 이전 연결을 재생성하지 않게 했는데, 일부 요청은 새로 연결을 생성하는 이유는?
- 서버 코드에서 while(true) 문을 사용하여 한 번 맺은 연결을 끊지 않고 재사용하도록 구현했다. 
- 이론적으로는 하나의 연결로 모든 요청을 처리해야 하지만, 실제 테스트 과정에서는 index.html 요청 시 다수의 새로운 연결이 생성되는 현상이 관찰되었다.

- 구글링 및 로그 분석 결과, 이는 브라우저의 병렬 연결(Parallel Connections) 특성 때문임을 알게 되었다. 
- 브라우저는 사용자에게 화면을 빠르게 보여주기 위해, 하나의 연결이 끝나기를 기다리지 않고 동시에(병렬로) 여러 리소스를 요청한다. 
- 크롬 등 주요 브라우저는 도메인당 최대 6개의 연결을 동시에 허용하므로, 서버가 연결을 유지하고 있더라도 브라우저는 병목을 줄이기 위해 추가적인 연결을 생성하는 것이다. 
- 로그에 찍힌 6개의 연결 생성 기록은 이러한 브라우저의 가속화 전략이 동작한 결과이다.
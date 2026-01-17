# HTTP 메시지 구조
- HTTP 요청의 메세지 구조는 다음과 같다.
```
<Request-Method> <SP> <Path-URL> <SP> <HTTP-version> <CRLF>
<Request-Header> <CRLF>
<CRLF>
<Request-Body>
```
이때, 웹 표준에서는 Request-Body를 읽을 때, Request-Header 중 `Transfer-Encoding`과 `Content-Length`를 기준으로 
InputStream에서 읽어들여야 한다. 두 헤더에 대해 HTTP 요청을 처리하는 방식이 다르다.
- 둘의 방식을 간단히 설명하자면 `Transfer-Encoding`은 Chunked 기반으로 애플리케이션 계층에서 HTTP 메시지를 조금씩 나눠 TCP로 넘겨주고, 
- 상대 쪽의 Transport 계층에서는 메시지가 완성될 때마다 애플리케이션 계층으로 읽어들여와 애플리케이션 계층에서 조합해 HTTP 메시지 전체를 완성시키는 방법이다.
- 반면, Content-Length는 TCP에 HTTP 메시지를 넘겨줄 때, 한 번에 넘겨주어 상대편에서도 전체를 한번에 읽어들일 수 있다.

# Transfer-Encoding이란?
## Transfer-Encoding 방식의 발단
- 이 방식은 동적 콘텐츠 전송과 응답 지연 최소화를 위해 등장했다.
  - Content-Length의 한계: 과거에는 HTTP 통신 시 전체 데이터의 크기(Content-Length)를 미리 알아야만 했다. 하지만 서버가 콘텐츠를 동적으로 생성하는 경우(예: DB 조회 결과가 얼마나 길어질지 모를 때), 전체 생성이 끝날 때까지 데이터 크기를 알 수 없다. 
  - 지연 시간(Latency) 문제: 전체 크기를 알기 위해 콘텐츠 생성이 완료될 때까지 서버가 데이터를 버퍼링해야 한다면, 클라이언트는 첫 번째 바이트를 받기까지 불필요하게 오랜 시간을 기다려야 한다 - TTFB(Time to First Byte) 증가 
  - HTTP/1.1 Keep-Alive: HTTP/1.1부터는 연결을 재사용하는 Keep-Alive가 기본이다. 연결을 끊지 않고 다음 요청을 받으려면, 현재 메시지가 어디서 끝나는지 명확히 알아야 한다. Transfer-Encoding은 전체 크기를 미리 알지 못해도 데이터를 조각(Chunk)으로 나누어 보냄으로써 스트리밍 전송을 가능하게 하고 메시지의 끝을 명확히 알릴 수 있게 해준다.

## Transfer-Encoding 헤더의 value 종류
- Transfer-Encoding 헤더에는 전송 시 사용할 인코딩 방식을 지정하며, 쉼표로 구분하여 여러 개를 적용할 수도 있다. 
  - chunked: 가장 대표적인 방식이다. 메시지 본문을 일정한 크기의 덩어리(Chunk)로 쪼개서 전송한다. 마지막에 크기가 0인 청크를 보내 전송이 끝났음을 알린다. 
  - compress: LZW 알고리즘을 사용하는 유닉스 compress 프로그램 방식을 의미한다. (현재는 잘 사용되지 않음)
  - deflate: zlib 구조와 deflate 압축 알고리즘을 사용하는 방식이다. 
  - gzip: LZ77과 32비트 CRC를 사용하는 GNU zip 방식을 의미한다. 
  - identity: 압축이나 수정 없이 그대로 전송함을 의미한다. (기본값)
> 참고: gzip, deflate 등은 주로 Content-Encoding 헤더에서 콘텐츠 자체를 압축할 때 사용되며, 전송 계층의 제어를 위한 Transfer-Encoding에서는 chunked가 압도적으로 많이 사용된다.

## `Transfer-Encoding : chuncked` 방식의 메시지 읽는 방식
1. Body에 대해 먼저 CRLF까지 첫 줄을 읽어들인다.
2. 읽은 값은 16진법 기준 byte 값으로 10진법으로 변환한 값이 해당 청크 메시지 Body의 길이가 된다.
3. 그 이후부터는 청크 메시지 Body의 시작이고, 해당 길이 만큼 읽어들이면 된다.
4. 2 ~ 3번을 반복하면서 청크 메시지 Body의 길이가 0인 경우, CRLF를 1번 더 읽어들이면 요청이 종료된다.

```
HTTP/1.1 200 OK
Content-Type: text/plain
Transfer-Encoding: chunked

7\r\n        (7바이트 데이터 시작)
Mozilla\r\n
9\r\n        (9바이트 데이터 시작)
Developer\r\n
7\r\n        (7바이트 데이터 시작)
Network\r\n
0\r\n        (종료 청크)
\r\n         (메시지 끝)
```

## 주의할 점 : Content-Length와의 우선순위와 body 길이
HTTP 표준(RFC 7230)에 따르면, 하나의 메시지에 Transfer-Encoding과 Content-Length가 동시에 존재할 경우 처리 방식에 주의해야 한다.
- 우선순위의 법칙: Transfer-Encoding 헤더가 존재하면 Content-Length 헤더는 반드시 무시되어야 한다. Transfer-Encoding이 적용된 시점에서 Content-Length 값은 신뢰할 수 없거나 의미가 없기 때문이다. 
- 보안 이슈 (HTTP Request Smuggling): 만약 프록시 서버와 백엔드 서버가 이 두 헤더의 우선순위를 다르게 처리한다면, 요청의 경계를 다르게 해석하게 되어 HTTP Request Smuggling 공격에 취약해질 수 있다. 따라서 보안을 위해 두 헤더가 같이 오면 Content-Length를 삭제하거나 요청을 거부하는 것이 안전하다. 
- Body 길이 산정: chunked 인코딩을 사용할 때는 전체 Body 길이를 미리 알 수 없으므로, 애플리케이션은 Inputstream이 종료(EOF 또는 0 청크)될 때까지 읽은 총 바이트 수를 계산하여 최종 Body 길이를 확정해야 한다.
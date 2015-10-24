Spring 4.x web application overview
==========================

***
* 작성자: 김지헌
	- e-mail: <ihoneymon@gmail.com>
	- Twitter: [@ihoneymon](https://twitter.com/ihoneymon)
	- 홈페이지: <http://honeymon.io>
		-	블로그: <http://java.ihoney.pe.kr>
	- 이노트리(<http://innotree.com>) 재직중


***
# SPRING FRAMEWORK
* 2003년, JDK 1.4 기반
  - <https://spring.io/blog/2004/03/24/spring-framework-1-0-final-released>
	- Rod Johnson, [Expert one-to-one J2EE Design and Development](http://www.wrox.com/WileyCDA/WroxTitle/Expert-One-on-One-J2EE-Design-and-Development.productCd-0764543857.html)에 적용한 예제를 개발자들이 합심하여 만들어낸 프레임워크가 바로 '스프링 프레임워크'다.
		+ [Source Download](http://www.wrox.com/WileyCDA/WroxTitle/Expert-One-on-One-J2EE-Design-and-Development.productCd-0764543857,descCd-DOWNLOAD.html)
* Annotation, REST, SPAs(Single Page Applications) 가 나오기 이전
* 변하는 환경에 맞춰 진화를 거듭
* 현재!
> 자바 애플리케이션 프레임워크 중에서 가장 널리 사용되고 있음

***
# Programming Model
> 프로그래밍 모델은 알고리즘 및 데이터 구조 모두의 발현을 포함한 컴퓨터 시스템에 관한 추상화다.

* `@Controller` - 2.5(2007)
	- <https://spring.io/blog/2007/11/19/spring-framework-2-5-released>
		> A new annotation-based controller model for Spring MVC supporting Servlet and Portlet environments

* REST - 3.0(2009)
	- <http://docs.spring.io/spring/docs/3.0.x/spring-framework-reference/html/new-in-3.html>
	- RESTful Service
		= `@ResponseBody`
		= `XML`, `JSON`
		= HttpConverters
		= <http://www.javacodegeeks.com/2010/06/spring-3-restful-web-services.html>
	- `@MVC`, XML `mvc` namespace
		= <http://docs.spring.io/spring/docs/3.0.x/spring-framework-reference/html/mvc.html>
* Async HTTP - 3.2(2012)
	> 비동기식 요청 처리에 기반한 Servlet 3.0 지원
	> Support for Servlet 3 based asynchronous request processing
	- <http://docs.spring.io/spring-framework/docs/3.2.0.RELEASE/spring-framework-reference/html/new-in-3.2.html>
	- <http://download.oracle.com/otn-pub/jcp/servlet-3.0-fr-eval-oth-JSpec/servlet-3_0-final-spec.pdf?AuthParam=1444536121_82e0bdfbde46ad2553640a9ebdba5275>
* WebSocket - 4.0(2013)
	- <https://spring.io/blog/2013/12/12/announcing-spring-framework-4-0-ga-release>
		+ <http://docs.spring.io/spring/docs/4.0.0.RELEASE/spring-framework-reference/htmlsingle/#spring-whats-new>
	- JAVA 8 지원

***
# 스프링 프레임워크의 성공포인트
* 간결하고, 깔끔하고, 핵심의 안정적인 설계
* 확장의 자유로움
* HTTP와 REST를 포용
* 강력한 커뮤니티! KSUG?
	- <http://ksug.org>

***
# 변화에 맞춰 끊임없이 진화!
* 웹은 가장 활발하게 개발되고 있는 분야 중 하나
* 웹에 대한 아이디어와 요구가 끊임없이 쏟아져 나옴
* 새로운 버전을 출시할 때마다 기능을 추가하고 향상시키고 있음

***
# `@Controller` methods
컨트롤러 애노테이션`@Controller`가 선언된 클래스의 메서드에 사용가능한 애노테이션
> method-level 로 사용가능한 애노테이션

* `@InitBinder`
* `@ModelAttribute`
* `@RequestMapping`
* `@ExceptionHandler`
  - 컨트롤러에서 발생하는 예외exception 에 대한 처리를 담당하는 메서드

***
# `@RestController`
* Spring 4.0 에 나타난 녀석
* `@RestController = @Controller + @ResponseBody`
* 특별한 건 없으니 패쓰!?

***
# `@ControllerAdvice`
* ControllerAdvice 설명
  - 전체 Controller 에 적용
* 메서드methods
  - `@InitBinder`
  - `@ModelAttribute`
  - `@ExceptionHandler`

## `@ControllerAdvice` - 4.0 이후 변화
`@ControllerAdvice`의 세부적인 정의가 가능해짐
* `@ControllerAdvice`
* `@ControllerAdvice(annotation=RestController.class)`
* `@ControllerAdvice(basedPackages="org.ksug")`

***
# `ResponseEntityExceptionHandler`
* `@ControllerAdvice`를 함께 사용하는 추상클래스
* Spring MVC 예외처리
* REST API 친화적임
* 응답몸체 안에다가 에러 상세정보를 담는다.
* 코드: `ResponseEntityExceptionHandler` 클래스를 확장
> 이 추상 클래스를 확장해서 쓰는 순간, `handleException` 메서드에 선언된 `@ExceptionHandler
`에 선언된 예외들을 모두 핸들링해야하는 부담감이 생깁니다.

```java
@ControllerAdvice
public class BeforeGlobalExceptionHandler extends ResponseEntityExceptionHandler {

    @ExceptionHandler(GlobalException.class)
    public ModelAndView defaultErorHandler(HttpServletRequest req, Exception e) throws Exception {
        if (null != AnnotationUtils.findAnnotation(e.getClass(), ResponseStatus.class)) {
            throw e;
        }

        ModelAndView mav = new ModelAndView("/static/templates/error/default.html");
        mav.addObject("url", req.getRequestURI());
        mav.addObject("message", e.getMessage());
        return mav;
    }

    public static class GlobalException extends Exception {
        private static final long serialVersionUID = 895362567863801024L;

        public GlobalException(String msg) {
            super(msg);
        }
    }
}
```

***
# `ResponseBodyAdvice` -
* `@ControllerAdvice`를 함께 사용하는 인터페이스
	- 4.1.에 추가됨
	- 컨트롤러에서 반환된 `@ResponseBody`와 `ResponseEntity`가 HttpMessageConverter에서 변환하기 전  그 사이에서 응답을 사용자정의
	- 코드: `@RestController` 애노테이션이 사용된 클래스의 헤더에 'KSUG' 헤더를 추가
	```java
	@ControllerAdvice(annotations = { RestController.class })
	public class HeaderModifierAdvice implements ResponseBodyAdvice<Object> {

	    @Override
	    public boolean supports(MethodParameter returnType, Class<? extends HttpMessageConverter<?>> converterType) {
	        return true;
	    }

	    @Override
	    public Object beforeBodyWrite(Object body, MethodParameter returnType, MediaType selectedContentType,
	            Class<? extends HttpMessageConverter<?>> selectedConverterType, ServerHttpRequest request,
	            ServerHttpResponse response) {
	        response.getHeaders().add("KSUG", "Modern Java web application with Spring");
	        return body;
	    }

	}
	```

## 4.2.
* `RequestBodyAdvice` interface 추가
```java
@ControllerAdvice(annotations = { RestController.class })
public class RequestInterceptor implements RequestBodyAdvice {

    @Override
    public boolean supports(MethodParameter methodParameter, Type targetType,
            Class<? extends HttpMessageConverter<?>> converterType) {
        return true;
    }

    @Override
    public Object handleEmptyBody(Object body, HttpInputMessage inputMessage, MethodParameter parameter,
            Type targetType, Class<? extends HttpMessageConverter<?>> converterType) {
        return body;
    }

    @Override
    public HttpInputMessage beforeBodyRead(HttpInputMessage inputMessage, MethodParameter parameter, Type targetType,
            Class<? extends HttpMessageConverter<?>> converterType) throws IOException {
        return inputMessage;
    }

    @Override
    public Object afterBodyRead(Object body, HttpInputMessage inputMessage, MethodParameter parameter, Type targetType,
            Class<? extends HttpMessageConverter<?>> converterType) {
        return body;
    }

}
```

***
# JACKSON 관련 이야기
* JSON 과 XML 처리에 Jackson 사용
* `ObjectMapper` builder
* 보다 자세한 사항은! [Latest Jackson integration improvements in Spring](https://spring.io/blog/2014/12/02/latest-jackson-integration-improvements-in-spring)
* 사용사례
  - [`@JsonView`](http://docs.spring.io/spring/docs/current/spring-framework-reference/html/mvc.html#mvc-ann-jsonview)
		+ `@ResponseBody`, `ResponseEntity` 를 사용한 컨트롤러 메서드에 `@JsonView`를 사용하면 Jackson에 의해서 직렬화 처리가 됨
  - [JSONP](http://docs.spring.io/spring/docs/current/spring-framework-reference/html/mvc.html#mvc-ann-jsonp)
	```java
	@ControllerAdvice
	public class JsonpAdvice extends AbstractJsonpResponseBodyAdvice {
	    public JsonpAdvice() {
	        super("callback");
	    }
	}
	```

***
# `@RequestMapping`
* `java.util.Optionall`(JDK 8) 지원 - 4.1
```java
@RequestMapping(value = "/optional", method = GET, produces = MediaType.TEXT_PLAIN_VALUE)
public ResponseEntity optionalRequestMapping(@RequestParam(value = "some-date") Optional<String> someDate) {
    StringBuilder sb = new StringBuilder("some-date: ");
    someDate.ifPresent(value -> sb.append(value.toString()));
    return ResponseEntity.ok(sb.toString());
}
```

* `ResponseEntity`/`RequestEntity` builder-style method
```java
@RequestMapping(value = "/model-attribute/method-argument")
public ResponseEntity useMethodArgument(@ModelAttribute("rest") Rest rest, BindingResult bindingResult) {
    if (bindingResult.hasErrors()) {
        return ResponseEntity.badRequest().build();
    } else {
        return ResponseEntity.ok(rest);
    }
}
```

* `@RequestMapping` 메서드 링크를 생성할 수 있는 `MvcUriComponentsBuilder`를 제공합니다.
```java
@RequestMapping(value = "/create", method = POST)
public ResponseEntity create() {
    Rest savedRest = repository.saveAndFlush(new Rest("builder-create"));

    UriComponents uriComponents = MvcUriComponentsBuilder.fromMethodName(FourPointOneController.class, "getRest",
            savedRest.getId()).build();
    return ResponseEntity.created(uriComponents.toUri()).build();
}
```

* `@ModelAttribute` 우선순위적용 ?
  - [SPR-6299](https://jira.spring.io/browse/SPR-6299)
	- BindingResult 적용
* 참고: [Spring framework 4.1 향상된 점](https://spring.io/blog/2014/07/28/spring-framework-4-1-spring-mvc-improvements)

***
# 정적자원
* ResourceHttpRequestHandler: 4.1
  - 어떤 곳(classpath, file system, etc)에 있든지 자원을 제공한다!
* 4.1부터 ResourceResolver 와 Transformer 체인 제공, Resource 반환
* [컨텐츠 기반 해시를 가진 Versioned URLs](http://docs.spring.io/spring/docs/current/spring-framework-reference/html/mvc.html#mvc-config-static-resources)
  - !???!?
* 참고
  - [Spring Framework 4.1 - handling static web resources](https://spring.io/blog/2014/07/24/spring-framework-4-1-handling-static-web-resources)
  - [Resource Handling in Spring MVC 4.1 - SpringOne 2014](http://www.slideshare.net/SpringCentral/resource-handling-spring-framework-41-41088162)
  - [Resource Handling in Spring MVC  - Adieu 2014, 봄싹(박용권)](https://github.com/arawn/resource-handling-in-springmvc)

***
# Groovy Markup Template(v 4.1)
* [Groovy template engine](http://www.groovy-lang.org/templating.html)
* HTML 템플릿용 DSL을 Groovy로 컴파일
* Groovy의 강력한 힘으로!

## Javascript Template(v 4.2)
* [스크립트 기반의 템플릿처리 지원](http://docs.spring.io/spring/docs/current/spring-framework-reference/htmlsingle/#view-script-dependencies)
* 참고
  - [Isomorphic templating with Spring Boot, Nashorn and React](https://speakerdeck.com/sdeleuze/isomorphic-templating-with-spring-boot-nashorn-and-react)

***
# MVC 설정
* [ViewResolver](https://docs.spring.io/spring-framework/docs/current/spring-framework-reference/htmlsingle/#mvc-config-view-resolvers) 등록지원
  - JavaConfig
  ```java
  @Configuration
  @EnableWebMvc
  public class WebConfig extends WebMvcConfigurerAdapter {
    @Override
    public void configureViewResolvers(ViewResolverRegistry registry) {
        registry.enableContentNegotiation(new MappingJackson2JsonView());
        registry.jsp();
    }
  }
  ```

  - XML
  ```xml
  <mvc:view-resolvers>
    <mvc:content-negotiation>
        <mvc:default-views>
            <bean class="org.springframework.web.servlet.view.json.MappingJackson2JsonView" />
        </mvc:default-views>
    </mvc:content-negotiation>
    <mvc:jsp />
  </mvc:view-resolvers>
  ```

* ViewController 설정
  - redirect, HttpStatusCodes, etc
  - [View Controllers](https://docs.spring.io/spring-framework/docs/current/spring-framework-reference/htmlsingle/#mvc-config-view-controller)
	```java
	/**
		* ViewController 등록
		*/
	@Override
	public void addViewControllers(ViewControllerRegistry registry) {
		 registry.addViewController("/error/default").setViewName("static/templates/error/default.html");
		 registry.addViewController("/error/400").setViewName("static/templates/error/400.html");
		 registry.addViewController("/error/404").setViewName("static/templates/error/404.html");
	}
	```

* [Path matching](http://docs.spring.io/spring-framework/docs/current/spring-framework-reference/html/mvc.html#mvc-config-path-matching)
```java
@Override
public void configurePathMatch(PathMatchConfigurer configurer) {
    configurer.setUseSuffixPatternMatch(true)
							.setUseTrailingSlashMatch(false)
            	.setUseRegisteredSuffixPatternMatch(true)
							.setPathMatcher(pathMatcher())
            	.setUrlPathHelper(urlPathHelper());
}

@Bean
public UrlPathHelper urlPathHelper() {
    return new UrlPathHelper();
}

@Bean
public PathMatcher pathMatcher() {
    return new AntPathMatcher();
}
```

***
# Async HTTP Request
* [Async HTTP Request](https://docs.spring.io/spring-framework/docs/current/spring-framework-reference/htmlsingle/#mvc-ann-async)
* Servlet 3.0+ Async requests
* 클라이언트에 이벤트 푸시, 긴 연산
* 쉽고 편하게 할 수 있다.
  - 컨트롤러에서 DeferredResult을 리턴하면!
  ```java
  @RequestMapping("/quotes")
  @ResponseBody
  public DeferredResult<String> quotes() {
      DeferredResult<String> deferredResult = new DeferredResult<String>();
      // Save the deferredResult somewhere..
      return deferredResult;
  }

  // In some other thread...
  deferredResult.setResult(data);
  ```
* 보다 다양한 경우에 프로그래밍할 수 있...
	- v4.0: `DeferredResult`
	- v4.1:  `ListenableFuture`는 `DeferredResult`보다 쉽게 비동기적이고 non-blocking 개발할 수 있음
* **Server-Sent events(v 4.2)**

***
# Web Messaging Architecture
* WebSocket -> Low-level transport
  - two-way communication over a socket
* SockJS -> fallback options
  - WebSocket emulation(IE < 10, proxy issue, etc..)
  - `WebSocket` 구현체가 어려운 문제부분을 처리...
	- SockJS의 특징
		+ schema가 `ws`가 아닌 `http`
		+ WebSocket과 같이 Browser에서 제공되는 library가 아닌, 외부 library 사용
		+ IE 6이상부터 지원합니다.
		+ Server 측에서도 websocket이 아닌 SockJS server side library를 사용
* STOMP -> application-level protocol
  - pub-sub, broadcasting of message
* 참고: [Spring 4.x에서의 WebSocket, SockJS, STOMP](http://netframework.tistory.com/424)
***
# STOMP Frame
```
>>> SEND
destination:/app/stomp/echo
content-length:19

{"name":"honeymon"} 
stomp.js:130 <<< MESSAGE
destination:/subscribe/echo
content-type:application/json;charset=UTF-8
subscription:sub-0
message-id:b9_b174p-0
content-length:39

{"name":"honeymon","comment":"Hello, "} 
```
* STOMP를 지원하기 위해서는 `@EnableWebSocketMessageBroker`과 `@Configuration`에서는 `AbstractWebSocketMessageBrokerConfigurer`를 상속받거나, `WebSocketMessageBrokerConfigurer` 인터페이스를 구현해야 한다.
`@Configuration`에서 할 일은 2가지다.
	- 1) EndPoint의 설정
	- 2) (option) STOMP URL에 대한 전역 prefix 설정
	- 3) (option) send에 대한 subscribe url의 prefix 설정
	- 4) `@EnableWebSocketMessageBroker` 설정
* `STOMP` 컨트롤러 속성
	- `@MessageMapping`:	STOMP client가 보내는 target url이다.
	- `@SendTo`:	STOMP client의 subscribe에 대한 target url을 지정한다. (지정되지 않은 경우, `@MessageMapping`에 지정된 `URL + @Configuration`에서 설정된 prefix URL을 이용한다. )
	- `@SubscribeEvent`	client에서 subscribe 할 수 있는 url을 지정한다. 특정 message가 발생하거나 event가 발생했을 때, Client에 값을 전송하는데 사한다.

***
# Handle Messages from WebSocket clients
* [Enable STOMP over WebSocket](http://docs.spring.io/spring/docs/current/spring-framework-reference/htmlsingle/#websocket-stomp-enable)
![](http://docs.spring.io/spring/docs/current/spring-framework-reference/htmlsingle/images/message-flow-simple-broker.png)

***
# Broadcast Messages to WebSocket clients
* [Sending Messages](http://docs.spring.io/spring/docs/current/spring-framework-reference/htmlsingle/#websocket-stomp-handle-send)

***
Spring Framework 4.2
---------------------
> 여기부터는 Spring Framework 4.2 이야기
* [Spring Framework 4.2 goes GA](http://spring.io/blog/2015/07/31/spring-framework-4-2-goes-ga)
  - 2015/07/31 Spring Framework 4.2. GA Release
* [Spring Framework 4.2.1 Available Now](https://spring.io/blog/2015/09/01/spring-framework-4-2-1-available-now)
  - 2015/09/01 Spring Framework 4.2.1. Release
* [New Features and Enhancements in Spring Framework 4.2](http://docs.spring.io/spring/docs/current/spring-framework-reference/htmlsingle/#_web_improvements_2)

***
# HTTP Streaming
* 새로운 리턴타입 `ResponseBodyEmmiter`
* 응답몸체에 객체 유형을 작성
  - HttpMessageConverter
  - 이전까지는... String, Byte[] 형태의 payload만...
* `ResponseEntity`와 비슷하게 동작
* 참고: [HTTP Streaming](http://docs.spring.io/spring/docs/current/spring-framework-reference/htmlsingle/#mvc-ann-async-http-streaming)

***
# Http Streaming Example
* 예제: [ResponseBodyEmitterController.java](https://github.com/ihoneymon/rocking-the-spring-4x-web-application/blob/master/src/main/java/org/ksug/seminar/spring4xweb/v42/ResponseBodyEmitterController.java)
	- 테스트: [ResponseBodyEmitterControllerTest.java](https://github.com/ihoneymon/rocking-the-spring-4x-web-application/blob/master/src/test/java/org/ksug/seminar/spring4xweb/v42/ResponseBodyEmitterControllerTest.java)

***
# Http Streaming, SSE-Style
* `SseEmitter` extends `ResponseBodyEmmiter`
* SSE formatting과 같지만 다르다.
* ResponseBodyEmmiter 스타일
```json
MockHttpServletResponse:
           Status = 200
    Error message = null
          Headers = {}
     Content type = null
             Body = 1445356982215{"content":"Hello, KSUG"}
    Forwarded URL = null
   Redirected URL = null
          Cookies = []
```

* SseEmitter 스타일
```json
MockHttpServletResponse:
           Status = 200
    Error message = null
          Headers = {Content-Type=[text/event-stream]}
     Content type = text/event-stream
             Body = event:message
										data:{"content":"Hello, KSUG"}

										event:greeting
										data:{"content":"Hello, Honeymon"}

										event:date
										data:1445356903847
    Forwarded URL = null
   Redirected URL = null
          Cookies = []
```

***
# Server-Sent events Example
* 예제: [SseEmitterController](https://github.com/ihoneymon/rocking-the-spring-4x-web-application/blob/master/src/main/java/org/ksug/seminar/spring4xweb/v42/SseEmitterController.java)
```java
@RestController
@RequestMapping("/v42")
public class SseEmitterController {

    @RequestMapping("/sse-events")
    public SseEmitter handle() throws IOException {
        SseEmitter sseEmitter = new SseEmitter();
        sseEmitter.send(event().name("message").data(new Message("Hello, KSUG")));
        sseEmitter.send(event().name("greeting").data(new Greeting("Hello, Honeymon")));
        sseEmitter.send(event().name("date").data(new Date()));
        sseEmitter.complete();
        return sseEmitter;
    }

    @Data
    @NoArgsConstructor
    @AllArgsConstructor
    public static class Message {
        private String content;
    }

    @Data
    @NoArgsConstructor
    @AllArgsConstructor
    public static class Greeting {
        private String content;
    }
}
```
	- 테스트: [SseEmitterControllerTest.java](https://github.com/ihoneymon/rocking-the-spring-4x-web-application/blob/master/src/test/java/org/ksug/seminar/spring4xweb/v42/SseEmitterControllerTest.java)


***
# HTTP Stream, Directly to Response
* 예제: [StreamingResponseBodyController.java](https://github.com/ihoneymon/rocking-the-spring-4x-web-application/blob/master/src/main/java/org/ksug/seminar/spring4xweb/v42/StreamingResponseBodyController.java)
```java
@Slf4j
@RestController
@RequestMapping("/v42")
public class StreamingResponseBodyController {

    /**
     * 파일전송시 유용할까??
     *
     * @return
     */
    @RequestMapping("/stream-events")
    public StreamingResponseBody handle() {
        return os -> {
            for (int i=1; i <= 10; i++) {
                String line = String.valueOf(i) + "\n";
                os.write(line.getBytes(Charset.forName("UTF-8")));
                os.flush();
                log.debug("Wrote value: " + i);
								sleep(1);
            }
        };
    }

    private static void sleep(int seconds) {
        try {
            Thread.sleep(seconds * 1000);
        }
        catch (InterruptedException ex) {
            // ignore
        }
    }
}
```

***
# HTTP Caching Updates
* 참고: <http://docs.spring.io/spring/docs/current/spring-framework-reference/htmlsingle/#mvc-caching>
* `CacheControl` builder
  - cache response: `CacheControl.maxAge(1, TimeUnit.HOURS) `
  - prevent caching: `CacheControl.noStore()`
  - public/private, mustRevalidate, and other directives
> 캐시컨트롤러`CacheControl` 클래스를 builder 스타일로 작성할 수 있다.

* Configurable in various paces
  - WebContentGenerator/Interceptor
  - ResourceHttpRequestHandler
  - ResponseEntity
> 캐시와 관련된 설정을 위의 세가지 부분에서 설정할 수 있다.

* Improved ETag/Last-Modified support in WebRequest
> 웹리퀘스트 에 있는 ETag, Last-Modified 지원

* 참고
	- [Support for the Cache-Control, ETag and Last-Modified response headers in Controllers](http://docs.spring.io/spring/docs/current/spring-framework-reference/htmlsingle/#mvc-caching-etag-lastmodified)
***
# CORS support
* [CORS support ](http://docs.spring.io/spring/docs/current/spring-framework-reference/htmlsingle/#cors)

* Layered approach
* Fine-grained Configuration
  - 예: 컨트롤러들에 `@CrossOrigin` 애노테이션 선언
	- Controller 레벨의 설정
		+ 메서드 레벨
		```java
		@RestController
		@RequestMapping("/account")
		public class AccountController {

			@CrossOrigin
			@RequestMapping("/{id}")
			public Account retrieve(@PathVariable Long id) {
				// ...
			}

			@RequestMapping(method = RequestMethod.DELETE, path = "/{id}")
			public void remove(@PathVariable Long id) {
				// ...
			}
		}
		```

		+ 타입 레벨
		```java
		@CrossOrigin(origins = "http://domain2.com", maxAge = 3600)
		@RestController
		@RequestMapping("/account")
		public class AccountController {

			@RequestMapping("/{id}")
			public Account retrieve(@PathVariable Long id) {
				// ...
			}

			@RequestMapping(method = RequestMethod.DELETE, path = "/{id}")
			public void remove(@PathVariable Long id) {
				// ...
			}
		}
		```

* URL 패턴에 의한 설정 집중
	- 예: 공통헤더즈(`csrf-token`, `x-auth-token`, etc) 허용
* 전역적인 CORS 설정
	- 간단설정
	```java
	@Configuration
	public class MyConfiguration {

	    @Bean
	    public WebMvcConfigurer corsConfigurer() {
	        return new WebMvcConfigurerAdapter() {
	            @Override
	            public void addCorsMappings(CorsRegistry registry) {
	                registry.addMapping("/api/**");
	            }
	        };
	    }
	}
	```

	- 복잡한 설정
	```java
	@Configuration
	@EnableWebMvc
	public class WebConfig extends WebMvcConfigurerAdapter {

		@Override
		public void addCorsMappings(CorsRegistry registry) {
			registry.addMapping("/api/**")
				.allowedOrigins("http://domain2.com")
				.allowedMethods("PUT", "DELETE")
				.allowedHeaders("header1", "header2", "header3")
				.exposedHeaders("header1", "header2")
				.allowCredentials(false).maxAge(3600);
		}
	}
	```  

***
# How CORS is supported
* Built-in support in AbstractHandlerMapping
  - dirves overall algorithm
* Sub-classes provide CORS metadata
  - e.g. `@CrossOrigin` 기반
  - 혹은 `CorsConfigurationSource` 를 구현하여 제어
* CorsProcessor property in `AbstractHandlerMapping`
  - CORS 체크를 실행하고, 응답헤더에 설정

***
# `@RequestMapping` as meta annotation
```java
@RequestMapping(method = RequestMethod.POST, produces = MediaType.APPLICATION_JSON_VALUE, consumes = MediaType.APPLICATION_JSON_VALUE)
public @interface PostJson {
    String value() default "";
}
//..
@PostJson("/account")
 public ResponseEntity<Account> add(Account account) {
     return ResponseEntity.ok(account);
 }
```

***
# Script Template
* [Script template](http://docs.spring.io/spring/docs/current/spring-framework-reference/htmlsingle/#view-script)
* Server and Client-side rendering
  - using same template engine(e.g. React)
* `ScriptTemplateView`, `ViewResolver`
  - built on Nashom(JDK 1.8)
* 서버에서 초기화해두고, 서버에서 가져온 데이터를 가지고 클라이언트 사이드에서 랜더링
* 보다 자세한 내용은!
  - [Isomorphic templating with Spring Boot, Nashorn and React](https://speakerdeck.com/sdeleuze/isomorphic-templating-with-spring-boot-nashorn-and-react)

***
# Misc(miscellaneous, 잡다한)
* Support HTTP byte-range requests
  - e.g. serving resource
* HandlerMethod argument in `@ExceptionHandler`
  - `@ControllerAdivce`
* MvcUriComponents customBaseUrl
  - e.g. 지역접두어locale prefix 를 매핑에 구현하지 않는다.
  - 요청의 컨텍스트 바깥쪽에서 사용(e.g. batch process)
* 참고: [웹 개선사항](http://docs.spring.io/spring/docs/current/spring-framework-reference/htmlsingle/#_web_improvements_2)


***
# STOMP/WebSocket
* 전역 `@ExceptionHandler` method
  - `@ControllerAdvice` 기반
* `@SendTo/SendToUser` 에 Destination value placeholder 정의
	- [SPR-12170: Support destination variable placeholders in @SendTo and @SendToUser for STOMP endpoints](https://jira.spring.io/browse/SPR-12170)
```java
@MessageMapping("/fleet/{fleetId}/driver/{driverId}")
@SendTo("/topic/fleet/{fleetId}")
public Simple simple(@DestinationVariable String fleetId, @DestinationVariable String driverId) {
    return new Simple(fleetId, driverId);
}
```

* 다중 앱 서버 사이에서 사용자 목적지 사용
  - STOMP "broker relay" 필요
	![broker relay](http://docs.spring.io/spring/docs/current/spring-framework-reference/htmlsingle/images/message-flow-broker-relay.png)
* SockJS 내에서 CORS 향상
  - 기본은, 같은 origin만 가능
	- [25.3.6 CORS Headers for SockJS](http://docs.spring.io/spring/docs/current/spring-framework-reference/htmlsingle/#websocket-fallback-cors)

***
# Simple Broker(STOMP over WebSocket)
* HeartBeat support
* SpEL-based message selector

***
# STOMP client
* 자바를 사용하여 WebSocket 혹은 TCP 사용
  - 4.1.에 추가된 `SockJsClient` 동작
* 테스트에 유용함
* 서버사이드로부터 STOMP broker 접근

***
Next: Spring 4.3 and 5.0
----
* [Coming up in 2016: Spring Framework 4.3 & 5.0](https://spring.io/blog/2015/08/03/coming-up-in-2016-spring-framework-4-3-5-0)


***
# KSUG 일꾼단 인원모집

안녕하세요, KSUG 일꾼단 김지헌 입니다. ^^
​
9월에 들어서면서 날씨가 휘릭~! 바뀌며 가을의 내음을 물씬 풍기는 나날이 계속되고 있습니다. 바쁜 일상속에서도 가끔씩 짬을 내어 밖으로 나가 푸른 하늘을 보고, 언제 피었는지 모를 길가에 코스모스를 만나는 가을 날을 보내시길 바랍니다. 그 후에는...
> 야근?
​
KSUG 일꾼단에서 커뮤니티 활동을 이끌어가실 새로운 분들을 추가모집합니다.

> 매년 봄마다 찾아오는 '스프링캠프' 뿐 아니라, 크고작은 행사를 함께 기획하고 준비하고 진행할 수 있는 분들을 모집하려고 합니다. 이를 통해 커뮤니티 운영의 경험을 공유하고 다양한 인맥을 쌓을 수 있는 초석을 다질 수 있는 좋은 기회가 될 것입니다.
​
사실 이런저런 행사를 준비하는데는 꽤 많은 시간과 노력을 필요로 합니다. 저희 일꾼단이 노회하다보니 참신한 아이디어를 짜내는 것에 한계에 이르렀습니다. 새로운 이들이 운영진에 합류하여 KSUG 일꾼단에 활기를 넣어주기를 간절히 바라고 있습니다.
> 8기통! 8기통!
​
![8기통! 8기통!](http://i.imgur.com/JxpXaL6.gif)
​
KSUG 일꾼단에 합께하길 원하시는 분은 언제나 [ksug일꾼단](mailto:worker@ksug.org)으로
> * 이름:
> * 연락처:
> * 지원동기:
​
를 적어서 보내주시면! 바로 연락을 드리고 저녁을 함께 먹으며 KSUG의 아름다운 미래, 밝은 내일을 이야기 해보겠습니다. +_+)b

***
# ● Spring Framework History
## 스프링 1.X
* - <https://spring.io/blog/2004/03/24/spring-framework-1-0-final-released>

## 스프링 2.x
* Spring 2.0 release
  - Sourceforge: <http://sourceforge.net/projects/springframework/files/springframework-2/>
* Spring 2.5 release: `@Controller`
	- <https://spring.io/blog/2007/11/19/spring-framework-2-5-released>
	> A new annotation-based controller model for Spring MVC supporting Servlet and Portlet environments

## 스프링 3.x
* Github: <https://github.com/spring-projects/spring-framework>
### Spring 3.0
  - <http://docs.spring.io/spring/docs/3.0.x/spring-framework-reference/html/new-in-3.html>
  - REST
    = `@ResponseBody`
    = `XML`, `JSON`
    = HttpConverters
    = <http://www.javacodegeeks.com/2010/06/spring-3-restful-web-services.html>
  - `@MVC`, XML `mvc` namespace
    = <http://docs.spring.io/spring/docs/3.0.x/spring-framework-reference/html/mvc.html>
### Spring 3.2
* Async HTTP
비동기식 요청 처리에 기반한 Servlet 3.0 지원

> Support for Servlet 3 based asynchronous request processing
  - <http://docs.spring.io/spring-framework/docs/3.2.0.RELEASE/spring-framework-reference/html/new-in-3.2.html>
  - <http://download.oracle.com/otn-pub/jcp/servlet-3.0-fr-eval-oth-JSpec/servlet-3_0-final-spec.pdf?AuthParam=1444536121_82e0bdfbde46ad2553640a9ebdba5275>

## 스프링 4.x
* JAVA 8 지원
* <http://docs.spring.io/spring/docs/4.0.0.RELEASE/spring-framework-reference/htmlsingle/#spring-whats-new>
* WebSocket
* <https://spring.io/blog/2013/12/12/announcing-spring-framework-4-0-ga-release>

***
# ● 참고
* [Spring Framework - wikipedia](https://en.wikipedia.org/wiki/Spring_Framework)
* [4.0.0 release](http://docs.spring.io/spring/docs/4.0.0.RELEASE/spring-framework-reference/htmlsingle/)
* [Spring 4 Web applications](http://www.springio.net/spring-4-web-applications/)
* [Spring Framework 4.0 Web Applications  - SpringOne 2014](http://www.slideshare.net/SpringCentral/s2gx2014-spring4webapps)
* [Overview of Spring 4.0 - 박용권, KSUG](https://github.com/arawn/overview-of-spring4)
* [Exception handling in Spring MVC](https://spring.io/blog/2013/11/01/exception-handling-in-spring-mvc)
* [Spring - Modify response headers after controller processing](http://mtyurt.net/2015/07/20/spring-modify-response-headers-after-processing/)
* [Using WebSocket to build an interactive web application](https://spring.io/guides/gs/messaging-stomp-websocket/)
* [CORS support in Spring Framework](https://spring.io/blog/2015/06/08/cors-support-in-spring-framework)
* [Workshop - From Spring 4.0 To 4.2](https://github.com/victorbuckservices/workshop-spring-4.0-to-4.2)
* [Isomorphic templating with Spring Boot, Nashorn and React](https://speakerdeck.com/sdeleuze/isomorphic-templating-with-spring-boot-nashorn-and-react)
* [Script template](http://docs.spring.io/spring/docs/current/spring-framework-reference/htmlsingle/#view-script)
* [HTTP Streaming](http://docs.spring.io/spring/docs/current/spring-framework-reference/htmlsingle/#mvc-ann-async-http-streaming)
* [Spring MVC 4.2: New and Noteworthy](http://www.slideshare.net/SpringCentral/spring-mvc-42-new-and-noteworthy-53171347)
* [Coming up in 2016: Spring Framework 4.3 & 5.0](https://spring.io/blog/2015/08/03/coming-up-in-2016-spring-framework-4-3-5-0)
* [STOMP](https://stomp.github.io/)
* [25.4 STOMP Over WebSocket Messaging Architecture](http://docs.spring.io/spring/docs/current/spring-framework-reference/htmlsingle/#websocket-stomp)

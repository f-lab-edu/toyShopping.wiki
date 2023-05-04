## 정적 자원 제공

### 정적 자원 연결 URL과 위치 설정하기

![정적자원제공1](https://user-images.githubusercontent.com/93811174/236075420-0463c7be-15ca-4dbb-960a-c44b17a17ced.png)
```
package todoapp.web;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.ResourceHandlerRegistry;
import org.springframework.web.servlet.config.annotation.ViewResolverRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;
import org.springframework.web.servlet.view.ContentNegotiatingViewResolver;

/**
 * Spring Web MVC 설정
 *
 * @author springrunner.kr@gmail.com
 */
@Configuration
public class WebMvcConfiguration implements WebMvcConfigurer {

    private Logger logger = LoggerFactory.getLogger(getClass());

    public WebMvcConfiguration() {
        logger.debug("스프링 MVC 설정자가 생성됩니다.");
    }

    @Override
    public void addResourceHandlers(ResourceHandlerRegistry registry) {
        // 리소스 핸들러를 등록, 정적 자원을 처리할 수 있다.
        // 핸들러: 스프링 MVC에서 요청을 처리하기 위해서 작성

        // http://localhost:8080/assets/css/todos.css
        // 브라우저에서 assets이라는 경로로 접근했을 때 매칭되는 경로에 해당하는 리소스를 어디서 제공할 건지 지정해 줄 수 있다.
        // 서블릿 컨텍스트 경로에서 정적 자원 제공
//        registry.addResourceHandler("/assets/**").addResourceLocations("assets/");

        // 파일 경로에서 정적 자원 제공
//        registry.addResourceHandler("/assets/**").addResourceLocations("file:A:\\todos\\files\\assets\\");

        // 클래스패스 경로에서 정적 자원 제공
//        registry.addResourceHandler("/assets/**").addResourceLocations("classpath:assets/");

        registry.addResourceHandler("/assets/**")
                .addResourceLocations("assets/", "file:A:\\todos\\files\\assets\\", "classpath:assets/");

    }
}
```
- /assets/** 와 같이 앤트(Ant-style) 경로 패턴을 사용해 정적 자원에 접근할 URL 패턴을 정의한다.
  - ? : 1개의 문자와 매칭
  - \* : 0개 이상의 문자와 매칭
  - \** : 0개 이상의 디렉터리와 매칭

### 정적 자원 위치 설정하기

![정적자원제공2](https://user-images.githubusercontent.com/93811174/236076267-4682d98e-4c47-4756-8b1c-1687c2377baa.png)
- servlet context 경로로부터 불러올 때는 아무런 접두사를 붙여주지 않아도 된다.

### 효율적인 정적 자원 제공을 위한 캐시 설정
- .setCachePeriod로 캐시 설정이 가능하다. 브라우저 캐시를 초 단위로 설정 할 수 있다. 보편적으로 1년을 권장한다.

### ResourceHttpRequestHandler와 ResourceLoader

- ResourceHttpRequestHandler는 정적 자원 요청을 처리하는 핸들러이다.
- ResourceLoader는 자원(Resource)을 불러오는 로더이다.
- DispatcherServlet은 ResourceHttpRequestHandler라는 컴포넌트를 통해서 정적 자원을 처리하는 것을 요청 위임을 해주고 있다.
- ResourceHttpRequestHandler는 ResourceLoader라고 하는 자원을 불러올 수 있는 컴포넌트로부터 어떤 위치에 있는 자원을 불러서 주입시켜 주는 것

### 자원(Resource)을 찾아주는 ResourceLoader 컴포넌트

![정적자원제공3](https://user-images.githubusercontent.com/93811174/236076751-549f3c10-402c-4bc1-879b-85dd29c1a6ea.png)

- 스프링은 파일이나 원격지에 있는 자원에서 일관된 방식으로 접근하고 사용할 수 있는 추상화 인터페이스로 리소스를 제공하고 있다.
- ResourceLoader 컴포넌트를 사용해서 불러올 수 있다. 자원의 위치를 넘기면 적합한 자원을 찾아서 반환해 주는 getResource라고 하는 메서드를 제공하고 있다.
- getResource는 문자열로 로케이션 정보를 받아 로케이션 정보를 기반으로 적절한 자원 실제적으로 클래스패스면 ClassPathResource 파일이면 FileSystemResource 리소스 정보를 일관된 방식으로 가져올 수 있도록 한다.

### 정적 자원 제공을 위한 스프링 부트 자동 구성

![정적자원제공4](https://user-images.githubusercontent.com/93811174/236077360-50935f72-d3ac-453a-88e0-16debe64e6c8.png)

- /**로 접근시 클래스패스 경로 /static(or /public, /resource. /META-INF/resources)에서 정적 자원을 제공한다.
- /webjars/**로 접근시 Webjars 컨텐트를 제공한다.
- 전체 URL로 어떤 URL로 접근하든지 스프링에 내부적으로 개발자가 개발한 핸들러가 제공되지 않는다면 클래스패스 경로의 static 또는 public, resources 또는 META-INF/resources로 부터 정적 자원을 제공할 수 있도록 설정 정보가 자동으로 구성된다.
- 외부 설정화, 즉 application.yml 파일을 통해서 정적 자원 자동 구성에 대한 전략을 변경할 수 있다.
- RequestHandler를 추가할 때 보면 디렉터리 유무에 따라서 스프링 부트가 자연스럽게 판단하고 제공한다. 직접적으로 스프링 MVC에 정적 자원 설정을 해줄 필요가 없고, 스프링 부트가 자동으로 구성해 두는 설정 전략을 활용한다.

- 출처 : https://fastcampus.co.kr/dev_academy_springrunner102

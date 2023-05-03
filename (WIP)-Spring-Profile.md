# Profile
- Profile은 프레임워크의 핵심 기능으로, **dev(개발), test(테스트), prod(프로덕션)와 같은 다양한 profile에 bean을 매핑**할 수 있다.
- 서로 다른 환경에서 서로 다른 profile을 활성화하여 필요한 빈만 사용할 수 있다.

**1. Bean에서 @Profile 사용**
- @Profile annotation을 사용하여 bean을 특정 프로필에 매핑하며, annotation은 단순히 하나(또는 여러) 프로필의 이름을 사용한다.
- 예를 들어, 개발 중에만 활성화되고 프로덕션에는 배포되지 않아야 하는 빈이 있을 때 아래와 같이 작성할 수 있다.
```
@Component
@Profile("dev")
public class DevDatasourceConfig
```
- dev profile로 해당 Bean에 @Profile annotation을 달면 개발 중에만 컴포넌트가 존재한다.
- 또한 프로필 이름 앞에 NOT 연산자(ex> !dev)를 붙여서 프로필에 제외할 수 있다.
```
@Component
@Profile("!dev")
public class DevDatasourceConfig
```
- dev profile이 활성화되어 있지 않은 경우에 컴포넌트가 활성화된다.

**2. Profiles 설정**

**2.1. WebApplicationInitializer Interface**
  - WebApplicationInitializer를 사용하여 ServletContext를 구성한다.
```
@Configuration
public class MyWebApplicationInitializer implements WebApplicationInitializer {
    @Override
    public void onStartup(ServletContext servletContext) throws ServletException {
        servletContext.setInitParameter("spring.profiles.active", "dev");
    }
}
```

**2.2. ConfigurableEnvironment**
- 환경에서 직접 profile 설정
```
@Autowired
private ConfigurableEnvironment env;
...
env.setActiveProfiles("someProfile");
```

**2.3. JVM 시스템 매개변수**
- profile 이름은 JVM 시스템 매개변수를 통해 전달할 수 있다. Application 시작 시 활성화된다.
```
-Dspring.profiles.active=dev
```

**3. Active Profiles 가져오기**
- Spring의 Active profile은 Bean 활성화/비활성화하기 위한 @Profile annotation으로 동작한다.
- 프로그래밍 방법으로는 **Environment**와 **spring.profiles.active**를 사용하는 두 가지 방법이 있다.

**3.1. Using Environment**
```
public class ProfileManager {
    @Autowired
    private Environment environment;

    public void getActiveProfiles() {
        for (String profileName : environment.getActiveProfiles()) {
            System.out.println("Currently active profile - " + profileName);
        }
    }
}
```
**3.2. spring.profiles.active 사용**
- spring.profiles.active 속성을 주입하여 프로필에 접근할 수 있다.
```
@Value("${spring.profiles.active}")
private String activeProfile;
```
- activeProfile 변수에는 **현재 활성화된 프로필의 이름이 포함되며** 여러 개가 있는 경우 쉼표로 구분된 이름이 포함된다.
- 활성화된 프로필이 없으면 IllegalArgumentException이 발생한다. 이를 방지하기 위해 기본값을 정의할 수 있다.
```
@Value("${spring.profiles.active:}")
private String activeProfile;
```
- 활성화된 프로필이 없으면 activeProfile에 빈 문자열만 포함된다.
```
public class ProfileManager {
    @Value("${spring.profiles.active:}")
    private String activeProfiles;

    public String getActiveProfiles() {
        for (String profileName : activeProfiles.split(",")) {
            System.out.println("Currently active profile - " + profileName);
        }
    }
}
```
- 출처 : https://www.baeldung.com/spring-profiles#the-default-profile
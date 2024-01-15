### 문제상황  
단위테스트를 진행하기 위해서 @WebMvcTest를 사용하였고, 이후 프로젝트를 build하는 과정에서 해당 에러가 발생하였습니다.   
``
JPA metamodel must not be empty
``  
디버깅 해본 결과 : Application클래스(main클래스)의 @EnableJpaAuditing에서 발생


### 원인  
@WebMvcTest 의 경우, @SpringBootTest(스프링 통합 테스트)와는 다르게 모든 컨텍스트를 로드하지 않습니다.  
[@Controller, @ControllerAdvice, @JsonComponent, Converter/GenericConverter, Filter, WebMvcConfigurer, HandlerMethodArgumentResolve] 와 같이 mvc관련 설정만 빈으로 등록이 됩니다.  

이 상태로 테스트를 실행하면, 테스트에 필요한 컨텍스트들을 로드하기 위해서 Application클래스를 실행하게 되는데, JPA Auditing 관련 빈이 등록이 안된 상태로 main클래스에 있던 @EnableJpaAuditing 어노테이션이 적용되었고, 이로인해 JPA metamodel must not be empty! 라는 에러를 불러일으켰습니다.  


### 해결방법 
1. @EnableJpaAuditing을 main클래스가 아닌, 별도의 설정클래스로 해당 어노테이션을 분리시킨다.
2. JPA Auditing 관련 빈(JpaMetaModelMappingContext)를 테스트클래스에 한정하여 MockBean으로 등록시킨다.  

2번의 경우, JPA Auditing에 관련이 없더라도 @MvcWebTest를 사용하는 모든 테스트클래스 @MockBean(JpaMetaModelMappingContext.class)를 붙혀줘야 하기 때문에, 1번방법을 사용하여 해결하였습니다.  

<img width="271" alt="스크린샷 2024-01-15 오후 11 06 16" src="https://github.com/WaterMe9/server/assets/80155336/ea0fe49a-6dac-42ac-9548-218602769557">



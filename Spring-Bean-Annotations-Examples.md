In this article, we’ll discuss the most common Spring bean annotations used to define different types of beans.

In this article, we will explore Spring bean annotations from org.springframework.stereotype package.

Diagram here

Three ways we can supply Configuration Metadata to Spring IoC container:

1. XML-based configuration
1. Annotation-based configuration
1. Java-based configuration

As we know that, we can mark the class with one of the annotations from the org.springframework.stereotype package and leave the rest to component scanning.
## @Component
The @Component annotation indicates that an annotated class is a "component". Such classes are considered as candidates for auto-detection when using annotation-based configuration and classpath scanning.

```java
import org.springframework.stereotype.Component;

@Component
public class TwitterCredentails {
    private String consumerKey;
    private String consumerSecrete;
    private String token;
    private String tokenSecrete;
	public String getConsumerKey() {
		return consumerKey;
	}
	public void setConsumerKey(String consumerKey) {
		this.consumerKey = consumerKey;
	}
	public String getConsumerSecrete() {
		return consumerSecrete;
	}
	public void setConsumerSecrete(String consumerSecrete) {
		this.consumerSecrete = consumerSecrete;
	}
	public String getToken() {
		return token;
	}
	public void setToken(String token) {
		this.token = token;
	}
	public String getTokenSecrete() {
		return tokenSecrete;
	}
	public void setTokenSecrete(String tokenSecrete) {
		this.tokenSecrete = tokenSecrete;
	}
}
```
By default, the bean instances of this class have the same name as the class name with a lowercase initial. On top of that, we can specify a different name using the optional value argument of this annotation.

Since @Repository, @Service, @Configuration, and @Controller are all meta-annotations of @Component, they share the same bean naming behavior. Also, Spring automatically picks them up during the component scanning process.

## @Controller
This annotation is simply a specialization of the @Component class and allows implementation classes to be autodetected through the classpath scanning.

We can define a Spring MVC controller with @Controller. Read more at http://www.javaguides.net/2018/11/the-spring-controller-and-restcontroller-annotations-with-examples.html

For example,
```java
@Controller
@RequestMapping("/api/v1")
public class EmployeeController {
    @Autowired
    private EmployeeRepository employeeRepository;

    @GetMapping("/employees")
    public List<Employee> getAllEmployees() {
        return employeeRepository.findAll();
    }
}
```
## @Repository
DAO or Repository classes usually represent the database access layer in an application, and should be annotated with @Repository.

As of Spring 2.5, this annotation also serves as a specialization of @Component, allowing for implementation classes to be autodetected through classpath scanning.

For example,
```java
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.CrudRepository;
import org.springframework.stereotype.Repository;

import java.util.List;

@Repository
public interface UserRepository extends CrudRepository<User, Long> {
    @Query(value = "select voiceId from User", nativeQuery = true)
    List<Object[]> findAllUserVoiceIds();

    User findByPersistedFacePersonId(String persistedFacePersonId);

    User findByUsername(String username);

    User findByVoiceId(String voiceId);

}
```

One advantage of using this annotation is that it has automatic persistence exception translation enabled. When using a persistence framework such as Hibernate, native exceptions thrown within classes annotated with @Repository will be automatically translated into subclasses of Spring’s DataAccessExeption.

To enable exception translation, we need to declare our own PersistenceExceptionTranslationPostProcessor bean:
```java
@Bean
public PersistenceExceptionTranslationPostProcessor exceptionTranslation() {
    return new PersistenceExceptionTranslationPostProcessor();
}
```
Note, that in most cases, Spring does the step above automatically.

Or, via XML configuration:

```xml
<bean class=
  "org.springframework.dao.annotation.PersistenceExceptionTranslationPostProcessor"/>
```
## @Service
The business logic of an application usually resides within the service layer – so we’ll use the @Service annotation to indicate that a class belongs to that layer:

This annotation serves as a specialization of @Component, allowing for implementation classes to be autodetected through classpath scanning.

```java
@Service
public class UserServiceImpl implements UserService {
    private static final Logger logger = LoggerFactory.getLogger(UserServiceImpl .class);
    
    @Autowired
    private UserRepository userRepository;
    // ...    
}
```

## @Indexed
The @Indexed annotation indicates that the annotated element represents a stereotype for the index.

The CandidateComponentsIndex is an alternative to classpath scanning that uses a metadata file generated at compilation time. The index allows retrieving the candidate components (i.e. fully qualified name) based on a stereotype. This annotation instructs the generator to index the element on which the annotated element is present or if it implements or extends from the annotated element. The stereotype is the fully qualified name of the annotated element.

```java
@Document
class Car {

  @Id
  String id ;

  @Indexed
  String manufacturer ;

}
```

Apart from the above annotations from org.springframework.stereotype package. Below are few Spring Bean configuration related annotations.
### Spring @Configuration Annotation with Example - http://www.javaguides.net/2018/09/spring-configuration-annotation-with-example.html

In this article, we will discuss a very important Spring Java based configuration annotation that is a @Configuration annotation with examples.

## Spring @Bean Annotation with Example - http://www.javaguides.net/2018/09/spring-bean-annotation-with-example.html

In this article, we will discuss Spring Java configuration based @Bean annotation with examples. We will also discuss different scenarios of how and when to use @Bean annotation.





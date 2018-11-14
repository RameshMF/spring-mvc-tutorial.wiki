In this quick article, we will discuss how to use @Component annotation in Spring-based applications.

The @Component annotation indicates that an annotated class is a "component". Such classes are considered as candidates for auto-detection when using annotation-based configuration and classpath scanning.

In short, @Component is a class level annotation. During the component scan, Spring Framework automatically detects classes annotated with @Component.

To learn more, visit official doc - https://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/stereotype/Component.html

## Spring @Component Annotation Example
Let’s create a very simple Spring boot maven application to showcase the use of Spring @Component annotation and how Spring autodetects it with annotation-based configuration and classpath scanning.

Create a simple Spring boot maven project and add following spring core dependency.
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

## Create Spring Component class - ComponentDemo.java
Let’s create a simple component class and mark it with @Component annotation.
```java
@Component
class ComponentDemo{
	public String getValue() {
		return "Hello World";
	}
}
```
## Running Spring Boot Application
```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.ConfigurableApplicationContext;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {

    public static void main(String[] args) {
        ConfigurableApplicationContext applicationContext = SpringApplication.run(DemoApplication.class, args);
        ComponentDemo componentDemo = (ComponentDemo) applicationContext.getBean("componentDemo");
        System.out.println(componentDemo.getValue());
    }
}


@Component
class ComponentDemo {
    public String getValue() {
        return "Hello World";
    }
}
```
## Output

By default, the bean instances of this class have the same name as the class name with a lowercase initial. On top of that, we can specify a different name using the optional value argument of this annotation.
```java
@Component("componentDemo")
class ComponentDemo {
    public String getValue() {
        return "Hello World";
    }
}
```
Since @Repository, @Service, @Configuration, and @Controller are all meta-annotations of @Component, they share the same bean naming behavior. Also, Spring automatically picks them up during the component scanning process.


In this article, we will discuss @RequestParam annotation to bind Servlet request parameters (that is, query parameters or form data) to a method argument in a controller.

In this example, we will use a Java-based configuration that is we configure the Spring Dispatcher Servlet and spring beans configuration using all Java Code (no XML).

Usually, we read the request parameter from the HTML form using HttpServletRequest object. let's look at below peice of code:
```java
@RequestMapping("/processFormVersionTwo")	
public String letsShoutDude(HttpServletRequest request, Model model) {
	// read the request parameter from the HTML form
	String theName = request.getParameter("studentName");
}
```
So Spring has a special annotation called @RequestParam, this will allow us to read a form data, and automatically bind it to a parameter coming into our method.

## @RequestParam Annotation Usage
@RequestParam annotation can be used in different ways and the following scenarios give more idea:
### 1. Binding a request parameter to a method parameter using 'name' or 'value' attribute of @RequestParam
```java
@RequestMapping("/request1")
@ResponseBody
public String handler(@RequestParam(name = "name") String name) {
  return "URL parameter <br> " 
		+ "name =" + name;
}
```
### 2. Binding request parameters to method parameters without using 'name' or 'value' attribute of @RequestParam.
```java
@RequestMapping("/request2")
@ResponseBody
public String handler(@RequestParam String firstName, @RequestParam String lastName) {

  return "URL parameters - <br>" 
		+ " firstName = " + firstName + " <br>" 
		+ " lastName = " + lastName;
}
```
### 3. If method parameter type is not String then Spring automatically converts to the appropriate type such as int, long, float etc.
```java
@RequestMapping("/request3")
@ResponseBody
public String handler(@RequestParam("name") String name, 
	 @RequestParam("age") int age,
	 @RequestParam("amount") double amount, 
	 @RequestParam("active") boolean active) {

  return "URL parameters - <br>" 
		+ " name = " + name + " <br>" 
		+ " age = " + age + " <br>" 
		+ " amount = " + amount
		+ " <br>" + " active = " + active;
}
```
### 4. Binding all request parameters to Map
```java
@RequestMapping("/request4")
@ResponseBody
public String handler(@RequestParam Map<String, String> params) {

  StringBuilder builder = new StringBuilder();
  builder.append("URL parameters - <br>");
  for (Entry<String, String> entry : params.entrySet()) {
	 builder.append(entry.getKey() + " = " + entry.getValue() + "<br>");
  }
  return builder.toString();
}
```
### 5. The required=false attribute of @RequestParam annotation is used to make method parameter as Optional i.e. it bind a null value to method parameter if request parameter is not present.
```java
@RequestMapping("/request5")
@ResponseBody
public String handler(@RequestParam("firstName") String firstName,
	 @RequestParam(name = "middleName", required = false) String middleName,
	 @RequestParam("lastName") String lastName) {

  return "URL parameters - <br>" 
		+ " firstName = " + firstName + " <br>" 
		+ " middleName = " + middleName + " <br>"
		+ " lastName = " + lastName;
}
```
### 7. Binding date and time request parameters to LocalDate and LocalTime using @DateTimeFormat and @RequestParam
```java
@RequestMapping("/request6")
@ResponseBody
public String handler(
	 @DateTimeFormat(pattern = "yyyy-MM-dd") @RequestParam("date") LocalDate date,
	 @DateTimeFormat(pattern = "HH:mm:ss") @RequestParam("time") LocalTime time) {

  return "URL parameters - <br>" 
		+ " date = " + date + " <br>" 
		+ " time = " + time;
}
```
### 8. Binding request parameter to array and list
```java
@RequestMapping("/request7")
@ResponseBody
public String handler(@RequestParam("country") String[] country, 
	 @RequestParam("city") List<String> city) {

  return "URL parameters - <br>" 
		+ " country = " + Arrays.asList(country) + " <br>" 
		+ " city = " + city;
}
```
### 9. Using default value of a method parameter if request parameter is not provided or has an empty value
```java
@RequestMapping("/request8")
@ResponseBody
public String handler(@RequestParam(name = "code", defaultValue = "10") int code
	) {

  return "URL parameters - <br>" 
		+ " code = " + code;
}
```

Let’s see a complete example of how to use the @RequestParam annotation to bind request parameters to method parameters in a controller.

## Tools and technologies used
* Spring MVC - 5.1.0 RELEASE
* JDK - 1.8 or later
* Maven - 3.5.1 
* Apache Tomcat - 8.5 
* IDE - STS/Eclipse Neon.3
* JSTL - 1.2.1

## Development Steps
1. Add Dependencies - pom.xml File
2. Create a Spring Controller Class - DemoController.java
3. Create Spring configuration - AppConfig.java
4. Create Servlet container initialization - MySpringMvcDispatcherServletInitializer.java
5. Build + Deploy + Run application

## 1. Add Dependencies - pom.xml File
Refer the following pom.xml file and add jar dependencies to your pom.xml.
```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>net.javaguides.springmvc</groupId>
  <artifactId>springmvc5-requestparam-annotation</artifactId>
  <packaging>war</packaging>
  <version>0.0.1-SNAPSHOT</version>
  <name>springmvc5-requestparam-annotation Maven Webapp</name>
  <url>http://maven.apache.org</url>
  
  <dependencies>
		<!-- https://mvnrepository.com/artifact/org.springframework/spring-webmvc -->
		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-webmvc</artifactId>
			<version>5.1.0.RELEASE</version>
		</dependency>

		<!-- JSTL Dependency -->
		<dependency>
			<groupId>javax.servlet.jsp.jstl</groupId>
			<artifactId>javax.servlet.jsp.jstl-api</artifactId>
			<version>1.2.1</version>
		</dependency>
		<dependency>
			<groupId>taglibs</groupId>
			<artifactId>standard</artifactId>
			<version>1.1.2</version>
		</dependency>

		<!-- Servlet Dependency -->
		<dependency>
			<groupId>javax.servlet</groupId>
			<artifactId>javax.servlet-api</artifactId>
			<version>3.1.0</version>
			<scope>provided</scope>
		</dependency>

		<!-- JSP Dependency -->
		<dependency>
			<groupId>javax.servlet.jsp</groupId>
			<artifactId>javax.servlet.jsp-api</artifactId>
			<version>2.3.1</version>
			<scope>provided</scope>
		</dependency>
	</dependencies>
	<build>
		<sourceDirectory>src/main/java</sourceDirectory>
		<plugins>
			<plugin>
				<artifactId>maven-compiler-plugin</artifactId>
				<version>3.5.1</version>
				<configuration>
					<source>1.8</source>
					<target>1.8</target>
				</configuration>
			</plugin>
		</plugins>
	</build>
</project>
```
## 2. Create a Spring Controller Class - DemoController.java
Create a DemoController class and annotated with @Controller annotation. The request handler methods in this class are annotated with @RequestMapping annotation and method parameters are annotated with @RequestParam annotation.

Use the @ResponseBody annotation to bind the handler method’s return type to the web response body.
```java
package net.javaguides.springmvc.requestparam;

import java.time.LocalDate;
import java.time.LocalTime;
import java.util.Arrays;
import java.util.List;
import java.util.Map;
import java.util.Map.Entry;

import org.springframework.format.annotation.DateTimeFormat;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.ResponseBody;

/**
 * @author Ramesh Fadatare
 */
@Controller
public class DemoController {

    /*
     * Binding a request parameter to a method parameter using 'name' or 'value'
     * attribute of @RequestParam
     */
    @RequestMapping("/request1")
    @ResponseBody
    public String handler(@RequestParam(name = "name") String name) {
        return "URL parameter <br> " +
            "name =" + name;
    }

    /*
     * Binding request parameters to method parameters without using 'name' or
     * 'value' attribute of @RequestParam.
     */
    @RequestMapping("/request2")
    @ResponseBody
    public String handler(@RequestParam String firstName, @RequestParam String lastName) {

        return "URL parameters - <br>" +
            " firstName = " + firstName + " <br>" +
            " lastName = " + lastName;
    }

    /*
     * If method parameter type is not String then Spring automatically converts
     * to the appropriate type such as int, long, float etc.
     */
    @RequestMapping("/request3")
    @ResponseBody
    public String handler(@RequestParam("name") String name,
        @RequestParam("age") int age,
        @RequestParam("amount") double amount,
        @RequestParam("active") boolean active) {

        return "URL parameters - <br>" +
            " name = " + name + " <br>" +
            " age = " + age + " <br>" +
            " amount = " + amount +
            " <br>" + " active = " + active;
    }

    /*
     * Binding all request parameters to Map
     */
    @RequestMapping("/request4")
    @ResponseBody
    public String handler(@RequestParam Map < String, String > params) {

        StringBuilder builder = new StringBuilder();
        builder.append("URL parameters - <br>");
        for (Entry < String, String > entry: params.entrySet()) {
            builder.append(entry.getKey() + " = " + entry.getValue() + "<br>");
        }
        return builder.toString();
    }

    /*
     * The required=false attribute of @RequestParam annotation is used to make
     * method parameter as Optional i.e. it bind a null value to method parameter
     * if request parameter is not present.
     */
    @RequestMapping("/request5")
    @ResponseBody
    public String handler(@RequestParam("firstName") String firstName,
        @RequestParam(name = "middleName", required = false) String middleName,
        @RequestParam("lastName") String lastName) {

        return "URL parameters - <br>" +
            " firstName = " + firstName + " <br>" +
            " middleName = " + middleName + " <br>" +
            " lastName = " + lastName;
    }

    /*
     * Binding date and time request parameters to LocalDate and LocalTime
     * using @DateTimeFormat and @RequestParam
     */
    @RequestMapping("/request6")
    @ResponseBody
    public String handler(
        @DateTimeFormat(pattern = "yyyy-MM-dd") @RequestParam("date") LocalDate date,
        @DateTimeFormat(pattern = "HH:mm:ss") @RequestParam("time") LocalTime time) {

        return "URL parameters - <br>" +
            " date = " + date + " <br>" +
            " time = " + time;
    }

    /*
     * Binding request parameter to array and list
     */
    @RequestMapping("/request7")
    @ResponseBody
    public String handler(@RequestParam("country") String[] country,
        @RequestParam("city") List < String > city) {

        return "URL parameters - <br>" +
            " country = " + Arrays.asList(country) + " <br>" +
            " city = " + city;
    }

    /*
     * Using default value of a method parameter if request parameter is not
     * provided or has an empty value
     */
    @RequestMapping("/request8")
    @ResponseBody
    public String handler(@RequestParam(name = "code", defaultValue = "10") int code) {

        return "URL parameters - <br>" +
            " code = " + code;
    }
}
```
## 3. Create Spring configuration - AppConfig.java

Create an AppConfig class and annotated with @Configuration, @EnableWebMvc, and @ComponentScan annotations as follows.
```java
package net.javaguides.springmvc.requestparam;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.EnableWebMvc;
import org.springframework.web.servlet.view.InternalResourceViewResolver;
import org.springframework.web.servlet.view.JstlView;

@Configuration
@EnableWebMvc
@ComponentScan(basePackages = {
    "net.javaguides.springmvc.requestparam"
})
public class AppConfig {

    @Bean
    public InternalResourceViewResolver resolver() {
        InternalResourceViewResolver resolver = new InternalResourceViewResolver();
        resolver.setViewClass(JstlView.class);
        resolver.setPrefix("/WEB-INF/views/");
        resolver.setSuffix(".jsp");
        return resolver;
    }
}
```
* The @Configuration is a class-level annotation indicating that an object is a source of bean definitions. 

* The @EnableWebMvc enables default Spring MVC configuration and provides the functionality equivalent to <mvc:annotation-driven/> element in XML based configuration.

* The @ComponentScan scans the stereotype annotations (@Controller, @Service etc...) in a package specified by basePackages attribute.


## 4. Create Servlet container initialization - MySpringMvcDispatcherServletInitializer.java
Let's configure Spring MVC Dispatcher Servlet and set up URL mappings to Spring MVC Dispatcher Servlet.

Create a container initializer class by extending the AbstractAnnotationConfigDispatcherServletInitializer class as follows.
```java
package net.javaguides.springmvc.requestparam;

import org.springframework.web.servlet.support.AbstractAnnotationConfigDispatcherServletInitializer;

public class MySpringMvcDispatcherServletInitializer extends AbstractAnnotationConfigDispatcherServletInitializer {

    @Override
    protected Class << ? > [] getRootConfigClasses() {
        // TODO Auto-generated method stub
        return null;
    }

    @Override
    protected Class << ? > [] getServletConfigClasses() {
        return new Class[] {
            AppConfig.class
        };
    }

    @Override
    protected String[] getServletMappings() {
        return new String[] {
            "/"
        };
    }

}
```
The AbstractAnnotationConfigDispatcherServletInitializer class, implements the WebApplicationInitializer, is implemented in Servlet 3.0+ environments in order to configure the ServletContext programmatically.

## 5. Build + Deploy + Run application
As we are using maven so first, we will build this application using following maven command:
```
clean install
```
Once build success, then we will run this application on tomcat server 8.5.
Once the application is up and running, use following URL to access request handler methods:
http://localhost:8080/springmvc5-requestparam-annotation
http://localhost:8080/springmvc5-requestparam-annotation/request1?name=Ramesh%20Fadatare

diagram here

http://localhost:8080/springmvc5-requestparam-annotation/request2?firstName=Ramesh&lastName=Fadatare

diagram here

http://localhost:8080/springmvc5-requestparam-annotation/request3?name=David&age=32&amount=1200.50&active=1

diagram here


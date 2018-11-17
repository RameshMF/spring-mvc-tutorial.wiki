In this tutorial, we will discuss the integration of Spring MVC 5, Spring Data JPA, Hibernate 5 and MySQL CRUD example. We will demonstrate CRUD(Create, Retrieve, Update, Delete) operations on a Customer as well as display list of customers from the MySQL database.

In this tutorial, we will use a Java-based spring configuration to configure Spring MVC, Spring Data JPA with hibernate etc.

Spring Data JPA provides CRUD API, so you don’t have to write boilerplate code. You just need to create a repository interface and spring will provide implementation automatically.

## Tools and technologies used
* Spring MVC - 5.1.0 RELEASE
* Spring Data JPA - 2.10 RELEASE
* Hibernate - 5.2.17.Final
* JDK - 1.8 or later
* Maven - 3.5.1
* Apache Tomcat - 8.5
* IDE - STS/Eclipse Neon.3
* JSTL - 1.2.1
* JSP - 2.3.1

Let me list out development steps so that it will be easy to develop and understand Spring MVC application step by step.
## Development Steps
1. Create Maven Web Application
2. Add Dependencies - pom.xml File
3. Project Structure
4. AppInitializer - Register a DispatcherServlet using Java-based Spring configuration
5. PersistenceJPAConfig - Spring Data JPA and Hibernate Configuration using Java-based Spring configuration
6. WebMvcConfig - Spring MVC Bean Configuration using Java-based Spring configuration
7. JPA Entity - Customer.java
8. Spring MVC Controller Class - CustomerController.java
9. Service Layer - CustomerService.java and CustomerServiceImpl.java
10. Spring Data JPA Repository - CustomerRepository.java
11. Custom Exception - ResourceNotFoundException.java
12. JSP Views - customer-form.jsp and list-customers.jsp
13. Serve Static Resources - CSS and JS
14. Build and Run an application
15. Demo

## 1. Create Maven Web Application

Let's create a Maven based web application either using a command line or from Eclipse IDE.
1. Use Guide to Create Maven Web Application link to create a maven project using a command line. 
1. Use Create Maven Web Application using Eclipse IDE link to create maven web application using IDE Eclipse.
Once you created maven web application, refer below pom.xml file jar dependencies.

## 2. Add Dependencies - pom.xml File
```xml
<project
    xmlns="http://maven.apache.org/POM/4.0.0"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>net.javaguides.springmvc</groupId>
    <artifactId>springmvc5-springdatajpa2-jsp-mysql-example</artifactId>
    <packaging>war</packaging>
    <version>0.0.1-SNAPSHOT</version>
    <name>springmvc5-springdatajpa2-jsp-mysql-example Maven Webapp</name>
    <url>http://maven.apache.org</url>
    <properties>
        <failOnMissingWebXml>false</failOnMissingWebXml>
        <spring.version>5.1.0.RELEASE</spring.version>
        <hibernate.version>5.2.17.Final</hibernate.version>
        <hibernate.validator>5.4.1.Final</hibernate.validator>
        <c3p0.version>0.9.5.2</c3p0.version>
        <jstl.version>1.2.1</jstl.version>
        <tld.version>1.1.2</tld.version>
        <servlets.version>3.1.0</servlets.version>
        <jsp.version>2.3.1</jsp.version>
        <log4j.version>1.2.17</log4j.version>
    </properties>
    <dependencies>
        <!-- Spring MVC Dependency -->
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-webmvc</artifactId>
            <version>${spring.version}</version>
            <exclusions>
                <exclusion>
                    <groupId>commons-logging</groupId>
                    <artifactId>commons-logging</artifactId>
                </exclusion>
            </exclusions>
        </dependency>
        <!-- Spring ORM -->
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-orm</artifactId>
            <version>${spring.version}</version>
        </dependency>
        <dependency>
            <groupId>org.hibernate</groupId>
            <artifactId>hibernate-entitymanager</artifactId>
            <version>${hibernate.version}</version>
        </dependency>
        <!-- Hibernate Validator -->
        <dependency>
            <groupId>org.hibernate</groupId>
            <artifactId>hibernate-validator</artifactId>
            <version>${hibernate.validator}</version>
        </dependency>
        <!-- https://mvnrepository.com/artifact/org.springframework.data/spring-data-jpa -->
        <dependency>
            <groupId>org.springframework.data</groupId>
            <artifactId>spring-data-jpa</artifactId>
            <version>2.1.0.RELEASE</version>
        </dependency>
        <!-- JSTL Dependency -->
        <dependency>
            <groupId>javax.servlet.jsp.jstl</groupId>
            <artifactId>javax.servlet.jsp.jstl-api</artifactId>
            <version>${jstl.version}</version>
        </dependency>
        <dependency>
            <groupId>taglibs</groupId>
            <artifactId>standard</artifactId>
            <version>${tld.version}</version>
        </dependency>
        <!-- Servlet Dependency -->
        <dependency>
            <groupId>javax.servlet</groupId>
            <artifactId>javax.servlet-api</artifactId>
            <version>${servlets.version}</version>
            <scope>provided</scope>
        </dependency>
        <!-- JSP Dependency -->
        <dependency>
            <groupId>javax.servlet.jsp</groupId>
            <artifactId>javax.servlet.jsp-api</artifactId>
            <version>${jsp.version}</version>
            <scope>provided</scope>
        </dependency>
        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
            <version>5.1.47</version>
        </dependency>
        <!-- logging -->
        <dependency>
            <groupId>org.slf4j</groupId>
            <artifactId>jcl-over-slf4j</artifactId>
            <version>1.7.20</version>
        </dependency>
        <dependency>
            <groupId>ch.qos.logback</groupId>
            <artifactId>logback-classic</artifactId>
            <version>1.1.7</version>
        </dependency>
    </dependencies>
    <build>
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
## 3. Project Structure
Standard project structure for your reference -
diagram here 

As the name suggests Spring MVC, look at the above diagram we are using Model-View-Controller approach. Model - HelloWorld.java View - helloworld.java Controller - HelloWorldController.java Next step, we will configure Spring beans using Java-based configuration.
## 4. AppInitializer - Register a DispatcherServlet using Java-based Spring configuration
## 5. PersistenceJPAConfig - Spring Data JPA and Hibernate Configuration using Java-based Spring configuration
## 6. WebMvcConfig - Spring MVC Bean Configuration using Java-based Spring configuration
## 7. JPA Entity - Customer.java
## 8. Spring MVC Controller Class - CustomerController.java
## 9. Service Layer - CustomerService.java and CustomerServiceImpl.java
## 10. Spring Data JPA Repository - CustomerRepository.java
## 11. Custom Exception - ResourceNotFoundException.java
## 12. JSP Views - customer-form.jsp and list-customers.jsp
## 13. Serve Static Resources - CSS and JS
## 14. Build and Run an application
## 15. Demo


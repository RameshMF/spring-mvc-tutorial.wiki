## What is Spring MVC?

Well, basically, it's a framework for building web applications in Java. As the name suggests, it's based on the
Model-View-Controller design pattern. And also, the nice thing about it is that it leverages the features of the Core Spring Framework, so you can leverage all of your inversion of control, and dependency of injection. So everything that you've learned in the class so far you'll be able to apply in Spring MVC.

## Spring MVC Benefits
* The Spring way of building web app UIs in Java
* Leverage a set of reusable UI components - Spring JSP custom tags
* Help manage application state for web requests - You can also manage your application state for web requests for session tracking, or application tracking.
* Process form data: validation, conversion etc
* Flexible configuration for the view layer

## How Spring MVC Works Behind the Scenes
1. Spring MVC Front Controller
1. Controller
1. Model
1. View Template

### 1. Spring MVC Front Controller
Everything starts off with that first incoming request and it encounters something called a front controller.
So the front controller is known as the dispatcher servlet. This dispatcher servlet is actually part of the Spring framework that is it's already developed by the Spring development team so you don't have to create this.

What this front controller will do is it will actually delegate the request to some other objects or items here in our system. As a developer, you will create the model, the view, and the controller MVC.

The front controller delegates the request to controller classes that's your actual business logic or your processing logic.

### Controller
The controller is the code that you will actually create. Basically, in this controller, this contains your business logic. So this is where you'll handle the request where you'll maybe read some form data then you'll take this data and store it or retrieve it. You may store it into a database or retrieve information from a web service.

### Model 
Basically, once you have your data and you're using it, then you can take that data and place it into the model.

So the model is just a container for your data and then you pass it back to the appropriate view template.

So the model again is your container, like your suitcase or your luggage, for shipping data between various parts

of your Spring MVC application.

So that model data will actually get passed over to the view template and they can actually handle that for displaying the data.

### View template
The most common view template that you'll use is JSP and JSTL.

Spring MVC is very flexible and it supports many different view template types - Thymeleaf, Groovy, Velocity, Freemarker, etc.

This model data comes over to your view template and then your JSP page can read that model data and display it.

So, say for example, you have a list of students or a list of products, then your JSP page can create a table to display that product list or that student list. Or, say for example, somebody is signing up for an airline flight or is signing up for a class, then your view template or your page can give them a confirmation, hey, you're registered for the class,
here's your confirmation number. 
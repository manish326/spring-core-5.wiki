# Spring 5

## What is new in Spring 5

* Updated minimum requirments for java 8 or higher.
* Upgraded Spring MVC to use new versions of Servlet API 4.0
* Added new reactive programming framework : Spring Webflex

## Inversion Of Control (IoC)
 
* The approach of outsourcing the construction and management of object.
* Outsource to an object factory.

## Spring Container

**Primary functions -**
* Create and manage objects (IoC)
* Inject Object's dependencies (Dependency Injection)

## Configuration Spring Container:
* XML Configuration file - Legacy
* Java Annotation - Modern
* Java Source Code - Modern

## Spring Development Process

**Configure your Spring Bean**

`<beans>`
	`<bean id="myCoach" `
		`class="com.lub2code.springdemo.BaseballCoach">`
	`</bean>`
`</beans>`

**Create a Spring Container**

Spring Container is generally known as ApplicationContext.

Specialized implementations-
* -ClassPathXmlApplicationContext
* -AnnotationConfigApplicationContext
* -GenericWebApplicationContext
* -Others...

`ApplicationContext context = new ClassPathXmlApplicationContext("applicationContext.xml");`

**Retrieve Bean from Spring Container**

`Coach theCoach = context.getBean("myCoach", Coach.class);`

## Injection Type

* Constructor Injection
* Setter Injection
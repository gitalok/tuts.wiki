**JVM**
JVM (Java Virtual Machine) is an abstract machine. It is a specification that provides runtime environment in which java bytecode can be executed.JVMs are available for many hardware and software platforms. JVM, JRE and JDK are platform dependent because configuration of each OS differs. But, Java is platform independent.The JVM performs following main tasks:

	* Loads code
	* Verifies code
	* Executes code
	* Provides runtime environment

**JRE**
JRE is an acronym for Java Runtime Environment.It is used to provide runtime environment.It is the implementation of
JVM.It physically exists.It contains set of libraries + other files that JVM uses at runtime.

**JDK** is an acronym for Java Development Kit.It physically exists.It contains JRE + development tools. 

**EJB** (Enterprise Java Beans) is a server-side software component that encapsulates the business logic of an application.  An EJB web container provides a runtime environment for web related software components, including computer security, Java servlet lifecycle management, transaction processing, and other web services. 

**JavaBeans** are classes that encapsulate many objects into a single object (the bean). They are serializable, have a zero-argument constructor, and allow access to properties using getter and setter methods. The name "Bean" was given[by whom?] to encompass this standard, which aims to create reusable software components for Java.

**Container**
In computer science, a container is a class, a data structure,[1][2] or an abstract data type (ADT) whose instances are collections of other objects. In other words; they are used for storing objects in an organized way following specific access rules. 
A Container is an object created to hold other objects that are accessed, placed, and maintained with the class methods of the container - queues, sets, lists, vectors, and caches all fit this description. These objects - the elements of the container - are usually allowed to be of any class and may be of the container class itself. Every Container should also have an associated Iterator type that can be used to iterate through the elements of the container.
Java programmers tend to call these types of classes "collections" rather than "containers". The Java Collections Framework provides implementations for many kinds of container classes, a typical implementation of a collection class in Java would be ArrayList or Hashtable. 
 
**Object-relational mapping** (ORM) is a technique (a.k.a. design pattern) of accessing a relational database from an object-oriented language (Java, for example). There are multiple implementations of ORM in almost every language; for example: Hibernate for Java, ActiveRecord for Ruby on Rails, Doctrine for PHP, and SQLAlchemy for Python. In Java, the ORM design is even standardized as JPA.
 
**The term "POJO"** initially denoted an ordinary Java object which does not follow any of the major Java object models, conventions, or frameworks; nowadays "POJO" may be used as an acronym for "Plain Old JavaScript Object" as well, in which case the term denotes a JavaScript object of similar pedigree.  Ideally speaking, a POJO is a Java object not bound by any restriction other than those forced by the Java Language Specification. A JavaBean is a POJO
 
 
**Dependency Injection (DI)** flavor of Inversion of Control. The Inversion of Control (IoC) is a general concept, and it can be expressed in many different ways and Dependency Injection is merely one concrete example of Inversion of Control. 

What is dependency injection exactly? Let's look at these two words separately. Here the dependency part translates into an association between two classes. For example, class A is dependent on class B. Now, let's look at the second part, injection. All this means is that class B will get injected into class A by the IoC. 

**Servlet container**(Tomcat, Jetty etc.) - Web container (also known as a Servlet container) is the component of a web server that interacts with Java servlets. A web container is responsible for managing the lifecycle of servlets, mapping a URL to a particular servlet and ensuring that the URL requester has the correct access rights.
 A web container handles requests for servlets, JavaServer Pages (JSP) files, and other types of files that include server-side code.

 **The ApplicationContext **container includes all functionality of the BeanFactory container, so it is generally recommended over the BeanFactory. BeanFactory can still be used for light weight applications like mobile devices or applet based applications where data volume and speed is significant. 
Spring bean - A bean is an object that is instantiated, assembled, and otherwise managed by a Spring IoC container. These beans are created with the configuration metadata that you supply to the container, for example, in the form of XML <bean/> definitions which you have already seen in previous chapters. 
 
 

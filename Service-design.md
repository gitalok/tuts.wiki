https://msdn.microsoft.com/en-in/library/ee658090.aspx

If the service will be deployed within a closed network, consider using Transmission Control Protocol (TCP) to maximize communication efficiency. If the service will be deployed into a public facing network, consider using the Hypertext Transfer Protocol (HTTP). 

 Set appropriate access permissions on resources for users, groups, and roles. Execute services under the most restrictive account that is appropriate.

Catch only exceptions that you can handle, and consider how you will manage message integrity when an exception occurs. Ensure that you correctly handle unhandled exceptions, and avoid using exceptions to control business logic. 

Ensure that you log exceptions, and that you do not reveal sensitive information in exception messages or log files.  

 Divide very large quantities of data into smaller chunks, and send them in sequence. 

 Design for idempotency in your message interface. Idempotency is the situation where you could receive duplicate messages from the same consumer, but should handle only one. In other words, an idempotent endpoint will guarantee that only one message will be handled, and all duplicate messages will be ignored. 

MVC - http://css.dzone.com/articles/web-mvc-java, http://www.dzone.com/tutorials/java/spring/spring-mvc-tutorial-1.html, https://developer.apple.com/library/mac/documentation/General/Conceptual/CocoaEncyclopedia/Model-View-Controller/Model-View-Controller.html

Mutli-layered architecture


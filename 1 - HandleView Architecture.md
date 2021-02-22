# HandleView Architecture

HandleView is *loosly* based on the Model-View-Controller style of web development.  As there is no server in this case, some liberties have to be overlooked and there is some bluring of the lines when it comes to separation of concerns, but where possible, the MVC pattern has been followed.

xHV uses Models to manage the state of the application in memory.  It uses Services by way of Dependency Injection to persist or fetch data from external systems.  It uses Controllers to do a vast number of things, including marshalling data around, responding to events, interpolating templates, building views etc.  And it uses View templates that are comprised of Components to render the user interface.

There are several other classes involved with plumbing such as 
- Configuration
- Logging
- Error handing
- Routing
- Rendering

[Read more about Models](2%20-%20Models.md)  
[Learn how Services work](3%20-%20Services.md)  
[Understand Controllers](4%20-%20Controllers.md)  
[Intro to Views](5%20-%20Views.md)






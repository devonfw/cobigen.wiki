= CRUD application based on OASP4 architecture

:toc:
toc::[]

== Generate a CRUD application based on OASP

With our templates for link:https://github.com/oasp/[OASP], you can generate a whole CRUD application from a single Entity class. You save the effort for creating, DAOs, Transfer Objects, simple CRUD use cases with REST services and even the client application can be generated.

=== OASP4J (Server)

For the server, files for all architectural layers (Data access, logic, and service layer) can be created based on your Entity class. After the generation, you have CRUD functionality for the entity from bottom to top which can be accessed via a RESTful web service. Details are provided in the link:https://github.com/devonfw/devon/wiki/tutorial-devon-generator[Devon wiki].

=== OASP4JS (Client)

Based on the REST services on the server, you can also generate an link:https://angularjs.org/[Angular] client based on link:https://github.com/oasp/oasp4js[OASP4JS]. With the help of link:https://nodejs.org/[Node.js], you have a working client application for displaying your entities within minutes!
# Architecture

[Home](https://github.com/Midgrad/Dreka/wiki/Home)

### Conception

Dreka is being developed as a part of Midgrad ecosystem and designed as lightweight, crossplaform and signle application groun control station. Dreka have modular architecture, which means that most of functionality delivired with dynamic loading modules (plugins). Modules based on  core library [kjarni](https://github.com/Midgrad/kjarni), and shared with other Midgrad solutions.

![image](https://user-images.githubusercontent.com/2522130/154931516-ab8f6fc5-17a7-48d0-bca1-294499754d48.png)


### Layers

**UI layer** layer can be represented with QML and WEB views, which can interact with QObject-based controllers using JSON-based API.  

**Presentation layer** contains controlles and adapter objects to chain UI views and domain objects work together without knoking of each other. 

**App layer** is the appliction logic layer providing initialization logic, loader, modules and dependency injection.  

**Domain layer** is the heart of the application, in contains buisnes (domain) logic classes, entities and value objects.

**Data source layer** contains infrastructure and endpoint-specific classes e.g protocols, databases, parsers and etc.

![image](https://user-images.githubusercontent.com/2522130/154932770-53550fa1-9c90-41f7-8aea-54ceba1a408b.png)

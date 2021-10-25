# Architecture

[Home](https://github.com/Midgrad/Dreka/wiki/Home)

### Conception

Dreka is being developed as a part of Midgrad ecosystem and designed as lightweight, crossplaform and signle application groun control station. Dreka have modular architecture, which means that most of functionality delivired with dynamic loading modules (plugins). Modules based on  core library [kjarni](https://github.com/Midgrad/kjarni), and shared with other Midgrad solutions.

### Layers

**UI layer** layer can be represented with QML and web (HTML + JS) views, which can interact with QObject-based controllers using JSON-based API.  

**Presentation layer** contains controlles and adapter objects to chain UI views and domain objects work together without knoking of each other. 

**App layer** is the appliction logic layer providing initialization logic, loader, modules and dependency injection.  

**Domain layer** is the heart of the application, in contains buisnes (domain) logic classes, entities and value objects.

**Data source layer** contains infrastructure and endpoint-specific classes e.g protocols, databases, parsers and etc.
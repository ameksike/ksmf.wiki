REST is an acronym for Representational State Transfer and an architectural style for distributed hypermedia systems. Roy Fielding first presented it in 2000 in his famous [dissertation](https://www.ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm).

Like other architectural styles, REST has its guiding principles and constraints. These principles must be satisfied if a service interface needs to be referred to as RESTful.

Ksike provide an easy way to create REST API services through a preconfigured skeleton project, for more information access to this link [KsMf REST API Project](https://github.com/ameksike/ksmf-skeleton-rest).

## Guiding Principles of REST
The six guiding principles or [constraints of the RESTful architecture](https://restfulapi.net/rest-architectural-constraints/) are:

### Uniform Interface
By applying the [principle of generality](https://www.d.umn.edu/~gshute/softeng/principles.html) to the components interface, we can simplify the overall system architecture and improve the visibility of interactions. Multiple architectural constraints help in obtaining a uniform interface and guiding the behavior of components.

The following four constraints can achieve a uniform REST interface:

- **Identification of resources**: The interface must uniquely identify each resource involved in the interaction between the client and the server.
- **Manipulation of resources through representations**: The resources should have uniform representations in the server response. API consumers should use these representations to modify the resources state in the server.
- **Self-descriptive messages**: Each resource representation should carry enough information to describe how to process the message. It should also provide information of the additional actions that the client can perform on the resource.
- **Hypermedia as the engine of application state**: The client should have only the initial URI of the application. The client application should dynamically drive all other resources and interactions with the use of hyperlinks.


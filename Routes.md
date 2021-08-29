Routing refers to how an application’s endpoints (URIs) respond to client requests. For an introduction to routing, .
Routing refers to determining how an application responds to a client request to a particular endpoint, which is a URI (or path) and a specific HTTP request method (GET, POST, PUT, and so on). For an introduction to routing see [basic routing](https://expressjs.com/en/starter/basic-routing.html).

### REST
```
-----------------------------------------------------
 METHOD | URL PATH             | CONTROLLER ACTION
-----------------------------------------------------
 GET      /prefix/resource        Controller::list
 GET      /prefix/resource/:id    Controller::select
 POST     /prefix/resource        Controller::insert
 PUT      /prefix/resource/:id    Controller::update
 PATCH    /prefix/resource/:id    Controller::update
 DELETE   /prefix/resource/:id    Controller::delete
 DELETE   /prefix/resource        Controller::clean
 -----------------------------------------------------
```
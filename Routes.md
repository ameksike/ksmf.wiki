Routing refers to how an application’s endpoints (URIs) respond to client requests. For an introduction to routing, .
Routing refers to determining how an application responds to a client request to a particular endpoint, which is a URI (or path) and a specific HTTP request method (GET, POST, PUT, and so on). For an introduction to routing see [basic routing](https://expressjs.com/en/starter/basic-routing.html).

The routes are defined from the main interface of the module definition, through a property called **'routes'**, which consists of a list of routes, each of this routes is defined as an object whose properties are described below:

- **route:** 
- **controller:**
- **action:**
- **method:**
- **middleware:** 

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

### Example
```js
const KsMf = require('ksmf');
class PersonModule extends KsMf.app.Module {

    initConfig() {
        this.routes = [
            {
                route: "/:id",
                controller: 'ShorterController',
                action: 'redirect',
                method: 'all'
            },
            {
                route: "/api" + this.prefix,
                controller: 'UrlController',
                method: 'rest',
                middleware: {
                    global: [(req, res, next) => {
                        const auth = this.helper.get('auth');
                        if (auth) {
                            auth.apikey(req, res, next);
                        }
                    }]
                }
            }
        ];
    }
}
module.exports = PersonModule ;
```

See the sections on [controllers ](https://github.com/ameksike/ksmf/wiki/Controllers) and [middleware](https://github.com/ameksike/ksmf/wiki/Middleware). 
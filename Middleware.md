### Overview
Middleware functions are functions that have access to the request object (req), the response object (res), and the next function in the application’s request-response cycle. The next function when it is invoked, executes the middleware succeeding the current middleware. For more information see the [middleware section](https://expressjs.com/en/guide/writing-middleware.html) of the express framework.

### Module
```js
const KsMf = require('ksmf');
class PersonModule extends KsMf.app.Module {

    initConfig() {
        this.routes = [
            {
                route: "/api" + this.prefix,
                controller: 'PersonController',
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
module.exports = PersonModule;
```

### Controller


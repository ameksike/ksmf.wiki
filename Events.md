KsMf defines a series of events that are emitted at different points in the application, which are described below:

### Sequential events list when starting the application
1. onInitConfig
2. onInitApp
3. onInitModules
4. onLoadModule
5. onInitRoutes
6. onLoadRoutes
7. onStart

### Other Events 
* onStop
* on404
* onError

These events are configured in the core.json in the events section.

### Event subscription example

```json
{
    "development": {
        "port": 3031,
        "host": "localhost",
        "protocol": "http",
        "log": 1,
        "module": {
            "load": [ "app" ]
        },
        "route": {
            "/": {
                "method": "get",
                "module": "app",
                "controller": "DefaultController",
                "action": "home"
            }
        },
        "event": {
            "onInitConfig": ["dao.wrapper"],
            "onInitModules": ["dao.wrapper"],
            "onLoadModule": ["dao.wrapper"]
        },
        "helper": {
            "dao": {
                "name": "ksmf",
                "type": "lib",
                "namespace": "dao.Sequelize",
                "dependency": {
                    "helper": "helper"
                }
            },
            "dao.wrapper": {
                "name": "ksmf",
                "type": "lib",
                "namespace": "dao.Wrapper",
                "dependency": {
                    "helper": "helper"
                }
            },
        }
    }
}
```
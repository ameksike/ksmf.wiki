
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
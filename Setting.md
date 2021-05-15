
### Complete example of configuration with 3 environments
``` [PROJECT_PATH]/cfg/core.json ```
```json
{
    "development": {
        "port": 3031,
        "host": "localhost",
        "protocol": "http",
        "log": 1,
        "module": {
            "load": [
                "etl",
                "app",
                {
                    "name": "ksmf",
                    "type": "lib",
                    "namespace": "task.Cron"
                }
            ]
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
            "sequelize": {
                "name": "ksmf",
                "type": "lib",
                "namespace": "dao.Sequelize",
                "dependency": {
                    "helper": "helper"
                }
            },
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
            "error": {
                "name": "ksmf",
                "type": "lib",
                "namespace": "app.Error"
            },
            "logger": {
                "name": "ksmf",
                "type": "lib",
                "namespace": "app.Logger"
            }
        },
        "cron": [{
            "env": "SCHEDULE_RETRIVE_DATA",
            "value": "0/1 * * * *",
            "target": {
                "type": "action",
                "module": "etl",
                "name": "LoginService",
                "action": "dailyProcessing"
            }
        }]
    },
    "production": {
        "port": 3000,
        "host": "localhost",
        "protocol": "http",
        "log": 1,
        "module": {
            "load": [
                "etl",
                "app",
                {
                    "name": "ksmf",
                    "type": "lib",
                    "namespace": "task.Cron"
                }
            ]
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
            "sequelize": {
                "name": "ksmf",
                "type": "lib",
                "namespace": "dao.Sequelize",
                "dependency": {
                    "helper": "helper"
                }
            },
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
            "error": {
                "name": "ksmf",
                "type": "lib",
                "namespace": "app.Error"
            },
            "logger": {
                "name": "ksmf",
                "type": "lib",
                "namespace": "app.Logger"
            }
        },
        "cron": [{
            "env": "SCHEDULE_RETRIVE_DATA",
            "value": "0/1 * * * *",
            "target": {
                "type": "action",
                "module": "etl",
                "name": "LoginService",
                "action": "dailyProcessing"
            }
        }]
    },
    "test": {
        "port": 3031,
        "host": "localhost",
        "protocol": "http",
        "log": 0,
        "module": {
            "load": [
                "etl",
                "app"
            ]
        },
        "route": {
            "/": {
                "method": "get",
                "module": "app",
                "controller": "DefaultController",
                "action": "home"
            }
        },
        "helper": {
            "Demo": {
                "name": "Crypto",
                "module": "app",
                "path": "service"
            },
            "dao": {
                "name": "DAOSequelize",
                "path": "service/DAO",
                "dependency": {
                    "helper": "helper"
                }
            }
        }
    }
}
```
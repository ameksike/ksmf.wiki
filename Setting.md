The framework configuration is divided into two main files
+ [PROJECT_PATH]/cfg/config.json
+ [PROJECT_PATH]/cfg/core.json

**config.json** refers to the configuration elements at the application or business domain level and instead **core.json** groups the configuration elements at the system level.


### Complete example of configuration with 3 environments

``` [PROJECT_PATH]/cfg/config.json ```
```json 
{
    "development": {
        "port": "5432",
        "host": "127.0.0.1",
        "database": "demodb",
        "username": "postgres",
        "password": "postgres",
        "dialect": "postgres",
        "protocol": "postgres"
    },
    "production": {
        "use_env_variable": "DATABASE_URL",
        "dialect": "postgres",
        "dialectOptions": {
            "ssl": {
                "rejectUnauthorized": false
             }
        }
    },
    "test": {
        "dialect": "sqlite",
        "protocol": "sqlite",
        "storage": ":memory:",
        "logging": false
    }
}
```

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
                "demo",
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
                "demo",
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
                "demo",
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
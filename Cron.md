
```json
{
    "development": {
        "port": 3031,
        "host": "localhost",
        "protocol": "http",
        "log": 1,
        "module": {
            "load": [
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
        "event": { },
        "helper": { },
        "cron": [
            {
                "env": "SCHEDULE_RETRIVE_DATA",
                "value": "0/1 * * * *",
                "target": {
                    "type": "action",
                    "module": "etl",
                    "name": "LoginService",
                    "action": "dailyProcessing"
                }
            }
        ]
    }
}
```
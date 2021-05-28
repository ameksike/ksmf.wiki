### Redefine Web App options 
Keep in mind that this framework is based on express in order to obtain its strengths and define a modular architecture. Therefore it is possible to modify the options of our application, redefining the method *Module::initApp*.

```js
const KsMf = require('ksmf');

class PersonModule extends KsMf.app.Module {

    initApp() {

        this.web.use((err, req, res, next) => {
            this.setError(err, req, res, next);
        });

        this.web.use(express.json());

        super.initApp(); 
    }

}
module.exports = PersonModule;

```

Note that the *Module::web* property has the **[Express Js](https://expressjs.com/es/)** app instance.
### Related topics 
+ [Web Server](https://github.com/ameksike/ksmf/wiki/Web-Server)
+ [Modules](https://github.com/ameksike/ksmf/wiki/Modules)
+ [Settings](https://github.com/ameksike/ksmf/wiki/Setting)
+ [Events](https://github.com/ameksike/ksmf/wiki/Events)
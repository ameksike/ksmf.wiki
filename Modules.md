### Module design
The design of a module can be as complex or simple as it is needed, all its parts are not mandatory, but it is required the main class of the module and at least one controller is required to respond to the requests, even the controllers can be avoid and the module itself responds to HTTP requests, although the latter option is not recommended.

![Screenshot](https://github.com/ameksike/ksmf/raw/main/doc/module.svg)


### Common example of module definition

```js
const KsMf = require('ksmf');
class PersonModule extends KsMf.app.Module { }
module.exports = PersonModule;

```

an example of the structure for the person module could be: 
```
+ person/
|    + config/
|    |    - routes.js
|    + controller/
|    |    - DefaultController.js
|    |    - DefaultController.spec.js
|    + service/
|    |    - DefaultService.js
|    + model/
|    |    - Person.js
|    - index.js
```
for more information on controllers see the section: **[Controllers](https://github.com/ameksike/ksmf/wiki/Controllers)**, also you can see [Data Base](https://github.com/ameksike/ksmf/wiki/DAO) section.


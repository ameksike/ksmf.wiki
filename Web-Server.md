### A typical KsMf project should have a structure similar to the one shown below: 
```
+ bin/
|    - server.js
+ cfg/
+ src/
+ db/
- package.json
- .env
- .gitignore
- README.md
```
### Example of a basic implementation of a Web Server [bin/server.js]
```js
try {
    const KsMf = require('ksmf');
    const app = new KsMf.app.WEB(__dirname + "/../");
    module.exports = app.init().run();
}
catch (error) {
    console.log('[ERROR]', error);
}
```

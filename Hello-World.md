
```
+ [PROJECT_PATH]/
|    + bin/
|    + cfg/
|    + src/
|    |    +    app/
|    |    |    -    index.js
|    - package.json
```


```js
const KsMf = require('ksmf');
class AppModule extends KsMf.app.Module {}
module.exports = AppModule;
```
It is recommended to create a first module in the **src** directory, it is usually called **app** or **home**. 
```
+ [PROJECT_PATH]/
|    + bin/
|    + cfg/
|    + src/
|    |    +    app/
|    |    |    -    index.js
|    - package.json
```

Each module must have a main file named index.js by naming convention. 
```js
const KsMf = require('ksmf');
class AppModule extends KsMf.app.Module {}
module.exports = AppModule;
```
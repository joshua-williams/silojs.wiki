* [Home](./home.md)

# Silo Configuration
Silo.js comes with zero configuration out of the box. For larger 
applications advance routing and middleware can be configured through `silo.config.js`.
```javascript
// routes.js
const router = require('silo/router');
router.get('/home', (req, res) => {
  res.sendHtml('<h1>Welcome to Silo</h1>')
})
```

```javascript
// silo.config.js
const routes = require('./routes');
module.exports = {
  routes:
}
```
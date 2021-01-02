# Silojs
* [Home](./home.md)
* [Configuration](./configuration.md)
* [Server Side Renering](./server-side-rendering.md)
* [Static Site Generator](./static-site-generator.md)
* [Router](./Router.md)
* [Controller](./controller.md)
* [Features](./features.md)

### Installation
Install as dependency.

`npm install --save silojs`

Install as package globally

`npm i -g silojs`

### Getting Started
```javascript
// index.js

const silo = require('silojs')
const port = 3000
// create instance of silojs
const app = silo();
// define catch all GET routes
app.get('/', (req, res) => res.send("Hello World"))
// run server on port 3000
app.listen(port, () => console.log(`SiloJs running on port ${port}`))
```
To run the application 
```bash
silo start
```

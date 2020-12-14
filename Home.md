# Silojs
* [Home](./)
* [Server Side Renering](./server-side-rendering.md)
* [Static Site Generator](./static-site-generator.md)
* [Router](./Router.md)
* [Controller](./controller.md)


### Getting Started
```javascript
const port = 3000
// create instance of silojs
const app = silo();
// define catch all GET routes
app.get('/', (req, res) => res.send("Hello World"))
// run server on port 3000
app.listen(port, () => console.log(`SiloJs running on port ${port}`))
```
[Home](./Home.md)

### Getting Started
```javascript
// Create silo instance
const app = silo();
// For all GET requests 
app.get('/', (req, res) => res.send("Hello World"))
```
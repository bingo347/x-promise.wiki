# x-promise
The library extends the functionality of native promises
<br><i>It's not polyfill!</i><br>ES5 compatible

## Installation
`npm install x-promise`

## Using
In node/browserify/webpack:
```javascript
require('x-promise')
```
No-conflict version, for use in other libraries (works only in node.js)
```javascript
const XPromise = require('x-promise/no-conflict')();
//or with any polyfill
const XMyPromise = require('x-promise/no-conflict')(MyPromise);
```
In browser (without module system):<br/>
copy x-promise.min.js to your public directory
```html
<!-- optional, for old browsers -->
<script src="//cdn.polyfill.io/v2/polyfill.min.js"></script>

<script src="/path/to/x-promise.min.js"></script>
```
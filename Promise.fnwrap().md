```javascript
Promise.fnwrap(function(resolve, reject, ...args))
```

It's wraper for construction
```javascript
function someFunc() {
    return new Promise((resolve, reject) => {

    });
}
```

## Example
```javascript
var someFunc = Promise.fnwrap((resolve, reject, arg1, arg2) => {/* ... */});
someFunc(arg1, arg2).then(result => {/* ... */});
```
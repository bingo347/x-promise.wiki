```javascript
Promise.coroutine(function*(...args))
```

Simple coroutine implementation for using generators as async functions

## Example
```javascript
var someFunc = Promise.coroutine(function*(arg1, arg2) {/* ... */});
someFunc(arg1, arg2).then(result => {/* ... */});
```
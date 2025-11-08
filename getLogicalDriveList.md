get all logical drive letters and their types.

### usage

callback:

```javascript
fswin.getLogicalDriveList(callback);
```

async:

```javascript
var result = await fswin.getLogicalDriveListAsync();
```

sync:

```javascript
var result = fswin.getLogicalDriveListSync();
```

- `callback` is a function that takes only one argument `result`.
- `result` is an object to store all drive letters and their types.

### example

```javascript
var fswin = require('fswin');

//test the sync version
console.log(fswin.getLogicalDriveListSync());

//test the async version
fswin.getLogicalDriveList(console.log);
```
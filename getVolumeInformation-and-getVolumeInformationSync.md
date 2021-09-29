get volume information for the specific root path.

### usage

async:

```javascript
fswin.getVolumeInformation(path, callback);
```

sync:

```javascript
var result = fswin.getVolumeInformationSync(path);
```

- `path` is a string specifies a volume.
- `callback` is a function to make callback with. it takes only one argument `result`.
- `result` is an Object when the path is accessible or undefined otherwise.

### example

```javascript
var fswin = require('fswin');
var path = 'c:\\';

//sync
console.log(fswin.getVolumeInformationSync(path));

//async
fswin.getVolumeInformationSync(path, console.log);
```
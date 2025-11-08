get information of the specific volume.

### usage

callback:

```javascript
fswin.getVolumeInformation(path, callback);
```

async:

```javascript
var result = await fswin.getVolumeInformationAsync(path);
```

sync:

```javascript
var result = fswin.getVolumeInformationSync(path);
```

- `path` is the root path of a volume.
- `callback` is a function that takes only one argument `result`.
- `result` is an Object when the path is accessible or null otherwise.

### example

```javascript
var fswin = require('fswin');
var path = 'c:\\';

//sync
console.log(fswin.getVolumeInformationSync(path));

//async
fswin.getVolumeInformation(path, console.log);
```
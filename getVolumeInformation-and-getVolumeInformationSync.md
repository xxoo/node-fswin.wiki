get volume information for the specific root path.

### usage

async:

```javascript
fswin.getVolumeInformation(volume, callback);
```

sync:

```javascript
var result = fswin.getVolumeInformationSync(volume);
```

- `volume` is a string specifies a volume.
- `callback` is a function to make callback with. it takes only one argument `result`.
- `result` is an Object when the path is accessible or undefined otherwise.

### example

```javascript
var fswin = require('fswin');
var volume = 'c:';

//sync
console.log(fswin.getVolumeInformationSync(volume));

//async
fswin.getVolumeInformation(volume, console.log);
```
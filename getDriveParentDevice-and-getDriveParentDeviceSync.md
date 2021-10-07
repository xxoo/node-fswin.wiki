get parent device id of the specific drive.

### usage

async:

```javascript
fswin.getDriveParentDevice(letter, callback);
```

sync:

```javascript
var result = fswin.getDriveParentDeviceSync(letter);
```

- `letter` is a letter of the alphabet.
- `callback` is a function to make callback with. it takes only one argument `result`.
- `result` is a string to indicate the instance id of the drive's parent device.

### example

```javascript
var fswin = require('fswin');
var letter = 'c';

//sync
console.log(fswin.getDriveParentDeviceSync(letter));

//async
fswin.getDriveParentDevice(letter, console.log);
```
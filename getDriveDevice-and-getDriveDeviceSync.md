get device path and device id of the specific drive.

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
- `result` is an object that contains `deviceNumber`, `devicePath`, `deviceId`, `parentDeviceId` of the drive.

### example

```javascript
var fswin = require('fswin');
var letter = 'c';

//sync
console.log(fswin.getDriveDeviceSync(letter));

//async
fswin.getDriveDevice(letter, console.log);
```
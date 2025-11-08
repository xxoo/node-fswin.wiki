get device path and device id of the specific drive.

### usage

callback:

```javascript
fswin.getDriveDevice(letter, callback);
```

async:

```javascript
var result = await fswin.getDriveDeviceAsync(letter);
```

sync:

```javascript
var result = fswin.getDriveDeviceSync(letter);
```

- `letter` is a letter of the alphabet.
- `callback` is a function that takes only one argument `result`.
- `result` is an object that contains `deviceNumber`, `devicePath`, `deviceId`, `parentDeviceId` of the drive or null when failed.

### example

```javascript
var fswin = require('fswin');
var letter = 'c';

//sync
console.log(fswin.getDriveDeviceSync(letter));

//async
fswin.getDriveDevice(letter, console.log);
```
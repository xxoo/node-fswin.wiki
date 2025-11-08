get device capabilities information by instance id.

### usage

callback:

```javascript
fswin.getDeviceCapabilities(id, callback);
```

async:

```javascript
var result = await fswin.getDeviceCapabilitiesAsync(id);
```

sync:

```javascript
var result = fswin.getDeviceCapabilitiesSync(id);
```

- `id` the instance id of a device.
- `callback` is a function that takes only one argument `result`.
- `result` is an object to store capabilities information or null when failed.

### example

```javascript
var fswin = require('fswin');
var id = fswin.getDriveDeviceSync('c').parentDeviceId;

//sync
console.log(fswin.getDeviceCapabilitiesSync(id));

//async
fswin.getDeviceCapabilities(id, console.log);
```
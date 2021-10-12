get device capabilities information by instance id.

### usage

async:

```javascript
fswin.getDeviceCapabilities(id, callback);
```

sync:

```javascript
var result = fswin.getDeviceCapabilitiesSync(id);
```

- `id` the instance id of a device.
- `callback` is a function to make callback with. it takes only one argument `result`.
- `result` is an object to store capabilities information.

### example

```javascript
var fswin = require('fswin');
var id = fswin.getDriveDeviceSync('c').parentDeviceId;

//sync
console.log(fswin.getDeviceCapabilitiesSync(id));

//async
fswin.getDeviceCapabilities(id, console.log);
```
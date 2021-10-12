get properties of the specific drive.

### usage

async:

```javascript
fswin.getStroageProperties(path, properties, callback);
```

sync:

```javascript
var result = fswin.getStroagePropertiesSync(path, properties);
```

- `path` is the device path of a drive. which is usually start with `\\\\?\\` or `\\\\.\\`.
- `properties` is an object to determine what properties to return. it may contain following names `deviceProperty`, `adapterProperty`, `deviceWriteCacheProperty`, `accessAlignmentProperty`, `deviceSeekPenalty`, `deviceTrim`, `deviceLBProvisioningProperty`, `devicePowerProperty`, `deviceCopyOffloadProperty`, `deviceMediumProductType`, `adapterRpmbProperty`, `deviceIoCapabilityProperty`, `adapterTemperatureProperty`, `deviceTemperatureProperty`, `adapterSerialNumber`
- `callback` is a function to make callback with. it takes only one argument `result`.
- `result` is an object when the path is accessible or undefined otherwise.

### example

```javascript
var fswin = require('fswin');
var path = '\\\\?\\c:';
var properties = {
  deviceProperty: true,
  adapterProperty: true,
  deviceWriteCacheProperty: true,
  accessAlignmentProperty: true,
  deviceSeekPenalty: true,
  deviceTrim: true,
  deviceLBProvisioningProperty: true,
  devicePowerProperty: true,
  deviceCopyOffloadProperty: true,
  deviceMediumProductType: true,
  adapterRpmbProperty: true,
  deviceIoCapabilityProperty: true,
  adapterTemperatureProperty: true,
  deviceTemperatureProperty: true,
  adapterSerialNumber: true
};

//sync
console.log(fswin.getStroagePropertiesSync(path, properties));

//async
fswin.getStroageProperties(path, properties, console.log);
```
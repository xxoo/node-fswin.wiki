change label for the specific volume.

### usage

async:

```javascript
fswin.setVolumeLabel(volume, label, callback);
```

sync:

```javascript
var result = fswin.setVolumeLabelSync(volume, label);
```

- `volume` is a string specifies a volume.
- `label` is a string you want to label the volume.
- `callback` is a function to make callback with. it takes only one argument `result`.
- `result` is a boolean value to indicate whether the operation is succeeded.


### usage

```javascript
var fswin = require('fswin');
var volume = 'c:';

//sync
console.log(fswin.setVolumeLabelSync(volume, 'test1'));

//async
fswin.setVolumeLabel(volume, 'test2', console.log);
```
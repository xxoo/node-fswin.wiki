get the total space and free space of a volume **for the current user**. which means the result can be different from the physical space when disk quota is enabled.

### usage

async:

```javascript
fswin.getVolumeSpace(volume, callback);
```

sync:

```javascript
var result = fswin.getVolumeSpaceSync(volume);
```

- `volume` is a string that specifies the path to a volume.
- `callback` is a function to make callback with. it takes only one argument `result`.
- `result` is an object that contains to properties: `TOTAL` and `FREE`.


### example
```javascript
var fswin = require('fswin');
var volume = 'c:\\';
//sync
var result = fswin.getVolumeSpaceSync(volume);
console.log('total space is: ' + result.TOTAL + ' Bytes, free sapce is' + result.FREE + ' Bytes.');

//async
console.log(fswin.getVolumeSpace(volume, function (result) {
	console.log('total space is: ' + result.TOTAL + ' Bytes, free sapce is' + result.FREE + ' Bytes.');
}) ? 'job queued' : 'failed to queue job');
```
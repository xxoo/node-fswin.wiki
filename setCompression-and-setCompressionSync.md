compress or decompress a file or directory on a NTFS Volume.

### usage

async:

```javascript
fswin.ntfs.setCompression(fileOrDir, [callback], [compress]);
```

sync:

```javascript
var succeeded = fswin.ntfs.setCompressionSync(fileOrDir, [compress]);
```

- `fileOrDir` is a string that specifies a file or dircetory.
- `callback` is a function to make callback with. it takes only one argument `succeeded`.
- `compress` is a boolean value to determine whether to compress or decompress.
- `succeeded` is a boolean value to indicate whether the operation is succeeded.

### example

```javascript
var fswin = require('fswin');
var fileOrDir = 'd:\\test';

//sync
console.log(fswin.ntfs.setCompressionSync(fileOrDir, true) ? 'succeeded' : 'failed');

//async
console.log(fswin.ntfs.setCompression(fileOrDir, function (succeeded) {
	console.log(succeeded ? 'succeeded' : 'failed');
}, false) ? 'job queued' : 'failed to queue job');
```
get the on disk size of an NTFS compressed file. if the file is not compressed, these functions will return the same value as the file's real size. if the file does not exist or is unaccessable, the return value will be 0.

### usage

async:

```javascript
fswin.ntfs.getCompressedSize(file, callback);
```

sync:

```javascript
var result = fswin.ntfs.getCompressedSizeSync(file);
```

- `file` is a string that specifies the path to a file
- `callback` is a function to make callback with. it takes only one argument `result`
- `result` is a number to indicate the commpressed size of the file.

### example
```javascript
var fswin = require('fswin');
var file = 'd:\\testfile.txt';

//sync
console.log('the compressed file size is: ' + fswin.ntfs.getCompressedSizeSync(file) + ' Bytes');

//async
console.log(fswin.ntfs.getCompressedSize(file, function (result) {
	console.log('the compressed file size is: ' + result + ' Bytes');
}) ? 'job queued' : 'failed to queue job');
```
### introduction

compress or decompress a file or directory on NTFS Volume.

### usage

async
```javascript
fsWin.ntfs.setCompression(fileOrDir,[callback],[compress]);
```

sync
```javascript
succeeded=fsWin.ntfs.setCompressionSync(fileOrDir,[compress]);
```

- `fileOrDir` is a string that specifies a file or dircetory.
- `callback` is a function to make callback with. it takes only one argument `succeeded`.
- `compress` is a boolean value to determine whether to compress or decompress.
- `succeeded` is a boolean value to indicate whether the operation is succeeded.

### example

```javascript
var fsWin=require('./fsWin.node');
var fileOrDir='d:\\\\test';

//sync
console.log(fsWin.ntfs.setCompressionSync(fileOrDir,true)?'succeeded':'failed');

//async
console.log(fsWin.ntfs.setCompression(fileOrDir,function(succeeded){
	console.log(succeeded?'succeeded':'failed');
},false)?'job queued':'failed to queue job');
```
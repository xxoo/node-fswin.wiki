get the on disk size of a NTFS compressed file. if the file is not compressed, these functions will return the same value as the file's real size.

### usage

async
```javascript
fsWin.ntfs.getCompressedFileSize(file,callback);
```

sync
```javascript
result=fsWin.ntfs.getCompressedFileSizeSync(file);
```

- `file` is a string that specifies the path to a file
- `callback` is a function to make callback with. it takes only one argument `result`
- `result` is a number to indicate the commpressed size of the file.

### example
```javascript
var fsWin=require('./fsWin.node');
var file='d:\\\\testfile.txt';

//sync
console.log('the compressed file size is: '+fsWin.ntfs.getCompressedFileSizeSync(file)+' Bytes');

//async
console.log(fsWin.ntfs.getCompressedFileSize(file,function(result){
	console.log('the compressed file size is: '+result+' Bytes');
})?'job queued':'failed to queue job');
```
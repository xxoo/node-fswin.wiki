### introduction

set or delete the 8.3 name of a file or directory. these functions have some requirements:

- NTFS file system
- you may need to run as administrator
- require win7 or latter to remove an existing short name
- the registry key `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\FileSystem\NtfsDisable8dot3NameCreation` must be 0(the default value).

for details, see http://msdn.microsoft.com/en-us/library/aa365543


### usage
async
```javascript
fsWin.ntfs.setShortName(pathToSet,[newShortName],[callback]);
```
sync
```javascript
succeeded=fsWin.ntfs.setShortNameSync(pathToSet,[newShortName]);
```

- `pathToSet` is a string that specifies the path to a file or directory.
- `newShortName` is a string to determine the new short name. if this argument is not supplied, the function will try to remove the short name.
- `callback` is a function to make callback with. it takes only one argument `succeeded`.
- `succeeded` is a bollean value that indicates whether the `newShortName` is been successfully set.

### example

```javascript
var fsWin=require('./fsWin.node');
var pathtoset='d:\\\\downloads';

//sync version
fsWin.findSync(pathtoset,function(file){
	console.log('short name is: "'+file.SHORT_NAME+'"');
});
if(fsWin.ntfs.setShortNameSync(pathtoset,'12345')){
	fsWin.findSync(pathtoset,function(file){
		console.log('new short name is: "'+file.SHORT_NAME+'"');
	});
}else{
	console.log('failed to set short name');
}

//async version
fsWin.findSync(pathtoset,function(file){
	console.log('short name is: "'+file.SHORT_NAME+'"');
});
fsWin.ntfs.setShortName(pathtoset,'abcde',function(succeeded){
	if(succeeded){
		fsWin.findSync(pathtoset,function(file){
			console.log('new short name is: "'+file.SHORT_NAME+'"');
		});
	}else{
		console.log('failed to set short name');
	}
});
```
set or delete the 8.3 name of a file or directory on a ntfs volume. these functions have some requirements:

- you may need to run as administrator
- require win7 or latter to remove an existing short name
- the registry key `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\FileSystem\NtfsDisable8dot3NameCreation` must be 0(the default value).

for details, see https://docs.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-setfileshortnamew


### usage

callback:

```javascript
fswin.ntfs.setShortName(pathToSet, [newShortName], [callback]);
```

async:

```javascript
var succeeded = await fswin.ntfs.setShortNameAsync(pathToSet, [newShortName]);
```

sync:

```javascript
var succeeded = fswin.ntfs.setShortNameSync(pathToSet, [newShortName]);
```

- `pathToSet` is a string that specifies the path to a file or directory.
- `newShortName` is a string to determine the new short name. if this argument is not supplied, the function will try to remove the short name.
- `callback` is a function that takes only one argument `succeeded`.
- `succeeded` is a boolean value that indicates whether the `newShortName` is been successfully set.

### example

```javascript
var fswin = require('fswin');
var pathtoset = 'd:\\downloads';

//sync version
fswin.findSync(pathtoset, function (file) {
	console.log('short name is: "' + file.SHORT_NAME + '"');
});
if (fswin.ntfs.setShortNameSync(pathtoset, '12345')) {
	fswin.findSync(pathtoset, function (file) {
		console.log('new short name is: "' + file.SHORT_NAME + '"');
	});
} else {
	console.log('failed to set short name');
}

//async version
fswin.findSync(pathtoset, function (file) {
	console.log('short name is: "' + file.SHORT_NAME + '"');
});
fswin.ntfs.setShortName(pathtoset, 'abcde', function (succeeded) {
	if (succeeded) {
		fswin.findSync(pathtoset, function (file) {
			console.log('new short name is: "' + file.SHORT_NAME + '"');
		});
	} else {
		console.log('failed to set short name');
	}
});
```
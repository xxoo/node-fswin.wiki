### introduction

converts paths between 8.3 name and long name.

these functions require a filesystem or network I/O, so there are both a block and non-block versions.

### usage

async:
```javascript
fsWin.convertPath(pathToConvert,callback,[isLong]);
```

sync:
```javascript
result=fsWin.convertPathSync(pathToConvert,[isLong]);
```

- `pathToConvert` is a string that specifies the path to convert.
- `callback` is a function to make callback with. it takes only one argument `result`.
- `isLong` is a boolean value to determine the result will be a long or a short path. default value is false.
- `result` is a string to indicate the converted path.

### example

```javascript
var fsWin=require('fsWin.node');
var paths=['C:\\\\PROGRA~1','C:\\\\program files\\\\Common Files','\\\\\\\\mycomputer\\\\sharefolder\\\\somedir\\\\anotherdir','c:\\\\','\\\\\\\\mycomputer\\\\sharefolder\\\\somedir','\\\\\\\\mycomputer\\\\sharedfolder\\\\'];
var i;
//test the sync version
//note: if the path does not exist, this function will return an empty string.
for(i=0;i<paths.length;i++){
	console.log('the long name of "'+paths[i]+'" is: "'+fsWin.convertPathSync(paths[i],true)+'" and its short name is "'+fsWin.convertPathSync(paths[i])+'"');
}
//test the async version
//note: this function returns false before the async call if error occurs
for(i=0;i<paths.length;i++){
	if(fsWin.convertPath(paths[i],function(path){
		this.convertPath(path,function(lpath){
			console.log('short name: "'+path+'" long name: "'+lpath+'"');
		},true);
	})){
		console.log('the async call will get your answer');
	}else{
		console.log('there is an unexpected error, the async call should not be called. but if it is called, do not trust the filename');
	}
}
```
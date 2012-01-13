### introduction

`dirWatcher` is a directory watcher that supplies some freture the `fs.watch()` doesn't contain.

- directory tree watching(with higher performance then recursion functions).
- more events(including added, removed, modified, renamed).
- with options.
- also watches the directory itself, not only its children(this feature requires vista or latter).

### usage

```javascript
watcher = new fsWin.dirWatcher(dirToWatch,callback,[options]);
```

- `watcher` is an object that constructed by `fsWin.dirWatcher`. it has a method `close()`.
- `dirToWatch` is a string that specifies a relative or full path to the directory you want to watch.
- `callback` is a function to make callback with. it accepts 2 arguments `event` and `message`. see the example for details.
- `options` is not required, see the example for details.

### example

```javascript
var fsWin=require('./fsWin.node');
var options={};
options[fsWin.dirWatcher.options.WATCH_SUB_DIRECTORIES]=true;//watch the directory tree
options[fsWin.dirWatcher.options.CHANGE_FILE_SIZE]=true;//watch file size changes, will fire in 'MODIFIED' event
options[fsWin.dirWatcher.options.CHANGE_LAST_WRITE]=true;//watch last write time changes, will fire in 'MODIFIED' event
options[fsWin.dirWatcher.options.CHANGE_LAST_ACCESS]=false;//watch last access time changes, will fire in 'MODIFIED' event
options[fsWin.dirWatcher.options.CHANGE_CREATION]=false;//watch creation time changes, will fire in 'MODIFIED' event
options[fsWin.dirWatcher.options.CHANGE_ATTRIBUTES]=false;//watch attributes changes, will fire in 'MODIFIED' event
options[fsWin.dirWatcher.options.CHANGE_SECUTITY]=false;//watch security changes, will fire in 'MODIFIED' event;
var watcher=new fsWin.dirWatcher(//the 'new' operator can be ignored
	'c:\\\\windows',//the directory you are about to watch
	function(event,message){
		if(event===fsWin.dirWatcher.events.STARTED){
			console.log('watcher started in: "'+message+'". on vista and latter, this message is a full path. and it could be different from the path that you passed in, as symlink will resolve to its target.');
		}else if(event===fsWin.dirWatcher.events.MOVED){
			console.log('the directory you are watching is moved to "'+message+'". this event will not fire on xp, and the message is also a full path. just like the "STARTED" event');
		}else if(event===fsWin.dirWatcher.events.ADDED){
			console.log('"'+message+'" is added. it could be created or moved to here.');
		}else if(event===fsWin.dirWatcher.events.REMOVED){
			console.log('"'+message+'" is removed. it could be deleted or moved from here.');
		}else if(event===fsWin.dirWatcher.events.MODIFIED){
			console.log('"'+message+'" is modified. this event does not contain any detail of what change is made.');
		}else if(event===fsWin.dirWatcher.events.RENAMED){
			console.log('"'+message.OLD_NAME+'" is renamed to "'+message.NEW_NAME+'"');
		}else if(event===fsWin.dirWatcher.events.ENDED){
			console.log('the watcher is about to quit. it is save to set the watcher to null or any other value now.');
		}else if(event===fsWin.dirWatcher.events.ERROR){
			if(message===fsWin.dirWatcher.errors.INITIALIZATION_FAILED){
				console.log('failed to initialze the watcher. any failure during the initialization may case this error. such as you want to watch an unaccessable or unexist directory.');
			}else if(message===fsWin.dirWatcher.errors.UNABLE_TO_WATCH_PARENT){
				console.log('failed to watch parent diectory. it means the "MOVED" event will nolonger fire. this error always occurs at the start up under winxp. since the GetFinalPathNameByHandleW API is not available.');
			}else if(message===fsWin.dirWatcher.errors.UNABLE_TO_CONTINUE_WATCHING){
				console.log('some error makes the watcher stop working. perhaps the directory you are watching is deleted or become unaccessable. the "ENDED" event will fire after this error.');
			}
		}
		//if you want to stop watching, call the close method
		//note: this method returns false if the watcher is already or being closed. otherwise true
		//if(this.close()){
		//	console.log('closing the watcher.');
		//}else{
		//	console.log('no need to close the watcher again.');
		//}
	},
	options//not required, and this is the default value, since filesize+lastwrite is usually enough to indicate a content change in most case.
);
```
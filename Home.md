**fsWin structure:**

- version(string)
- ntfs(object)
    - getCompressedFileSize(and sync)
    - setShortName(and sync)
- dirWatcher(constructor)
- find(and sync)
- setAttributes(and sync)
- splitPath
- [convertPath](wiki/convertPath-and-convertPathSync)(and sync)
- getVolumeSpace(and sync)
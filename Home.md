**structure of fsWin:**

- version(string)
- ntfs(object)
    - [getCompressedFileSize](wiki/getCompressedFileSize-and-getCompressedFileSizeSync)(and sync)
    - [setCompression](wiki/setCompression-and-setCompressionSync)(and sync)
    - [setShortName](wiki/setShortName-and-setShortNameSync)(and sync)
- [dirWatcher](wiki/dirWatcher)(constructor)
- [find](wiki/find-and-findSync)(and sync)
- [setAttributes](wiki/setAttributes-and-setAttributesSync)(and sync)
- [splitPath](wiki/splitPath)
- [convertPath](wiki/convertPath-and-convertPathSync)(and sync)
- [getVolumeSpace](wiki/getVolumeSpace-and-getVolumeSpaceSync)(and sync)
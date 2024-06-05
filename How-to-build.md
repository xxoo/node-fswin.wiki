first you need to install [Visual Studio](http://www.visualstudio.com) 2019 or later.

then you need to install [Python](https://www.python.org/downloads/windows)

then you need to install node-gyp
```
npm -g install node-gyp
```
then you need to clone the repo
```
git clone https://github.com/xxoo/node-fswin.git
cd node-fswin
```
finally you can build the source

for `node.js`:
```
node-gyp rebuild
```
for `electron`:
```
node-gyp rebuild --target=x.x.x --dist-url=https://atom.io/download/electron
```
for `nw.js` please follow the [official document](https://nwjs.readthedocs.io/en/latest/For%20Users/Advanced/Use%20Native%20Node%20Modules/)
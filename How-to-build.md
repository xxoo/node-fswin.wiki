first you need to install [Visual Studio](http://www.visualstudio.com) 2010 or later.

then you need to install [Python](https://www.python.org/downloads/windows) 2.7.3 or later(not 3.x)

then you need to install node-gyp
```
npm -g install node-gyp
```
then you need to clone the repo
```
git clone https://github.com/xxoo/node-fswin.git
```
finally you can build the source.

for nodejs:
```
cd node-fswin
node-gyp rebuild
```
for electron:
```
cd node-fswin
node-gyp rebuild --target=x.x.x --dist-url=https://atom.io/download/electron
```
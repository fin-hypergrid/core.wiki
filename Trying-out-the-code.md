There are several approaches to downloading the code.

### Alternative # 0: Build and run the demo
This is the quickest & easiest, but is not typical of application development, meant really for working on Hypergrid itself with the intention of contributing back to the open source project. The gulp file will create the Hypergrid build file (a bundled version of just Hypergrid core), and then separately build and run the demo (which currently uses the build file).
```bash
# clone the alpha branch
git clone https://github.com/fin-hypergrid/core.git hypergrid
cd hypergrid
git checkout 3.0.0-alpha # fyi: this is a tag, not a branch

# install dependencies
npm install

# bundle Hypergrid itself; bundle the demo app; serve the app
gulp
```

### Alternative # 1: install the npm module
 
This is the recommended approach for serious development:
```bash
# create an app
mkdir app
cd app
npm init # accept all the defaults for the interactive questions
echo "var Hypergrid = require('fin-hypergrid');" > index.js
echo "var grid = new Hypergrid({ data: [{ a:5, b:7 },{ a:10, b:20 }] });" >> index.js
echo '<body><script src="build.js"></script></body>' > index.html
```
Normally (once 3.0.0 is released and published on npm):
```bash
npm --save fin-hypergrid
```
Until then however, you have to edit package.json, adding:
```json
  "dependencies": {
    "fin-hypergrid": "github:fin-hypergrid/core#3.0.0-alpha"
  },
```
And then install it directly from the github tagged commit:
```bash
npm install
```
The rest is the same for either of the above install methods:
```bash
# bundle the app
browserify index.js -do build.js # -d ("debug") includes source map in output

# run the app in the browser
open index.html # caveat: open only works on the mac
```

### Alternative # 2: Clone the repo from GitHub
This example shows cloning the repo but not creating a build file (or the demo) but rather bundling Hypergrid together with your app. Alternative # 1 does pretty much the same thing and is simpler. As noted above (Alternative # 0), cloning the repo is not recommended unless you intend to be woking on Hypergrid itself. This is a needlessly complicated alternative compared to # 1.
```bash
# clone the alpha branch
git clone https://github.com/fin-hypergrid/core.git hypergrid
cd hypergrid
git checkout 3.0.0-alpha # fyi: this is a tag, not a branch

# create an app
mkdir ../app
cd ../app
npm init # accept all the defaults for the interactive questions
npm install 'file:../fin-hypergrid'
cat package.json # see how npm install created dependency
echo "var Hypergrid = require('fin-hypergrid');" > index.js
echo "var grid = new Hypergrid({ data: [{ a:5, b:7 },{ a:10, b:20 }] });" >> index.js
echo '<body><script src="build.js"></script></body>' > index.html

# bundle the app
browserify index.js -do build.js # -d ("debug") includes source map in output

# run the app in the browser
open index.html # caveat: open only works on the mac
```

### Alternative # 3: Use the build file from the CDN
Simplest application creation, but not for serious development.
1. From the command line:
```bash
# create an app
mkdir app
cd app
echo '<body><script src="fin-hypergrid.js"></script>' > index.html
echo '<script src="build.js"></script></body>' >> index.html
```
2. From the browser, **Save** https://fin-hypergrid.github.io/core/3.0.0-alpha/build/fin-hypergrid.js to `app` folder
3. From the browser, **Open** `index.html`

### Alternative # 4: Fork the repo
Not recommended.

### Browserify dependency
Alternatives # 1 and # 2 above depend on browserify. To install it:
```bash
npm install -g browserify
```

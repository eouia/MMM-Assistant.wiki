- Electron Rebuild
```
npm install --save-dev electron-rebuild

sudo apt-get install libmagic-dev libatlas-base-dev

./node_modules/.bin/electron-rebuild --pre-gyp-fix
```
```
"scripts": {
    "preinstall": "sudo apt-get update && sudo apt-get upgrade && sudo apt-get install libmagic-dev libatlas-base-dev libasound2-dev sox libsox-fmt-all libttspico-utils",
    "postinstall": "cd MMM-Assistant && npm install --save-dev electron-rebuild && ./node_modules/.bin/electron-rebuild --pre-gyp-fix"
  },
```
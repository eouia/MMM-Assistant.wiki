## Issues
This is urgent issue page for solving problems

### no repository, no license warning on Step 2.
That is not important, just ignore them.

### Cannot find module... (esp. related with `electron` ver 1.7)
This is caused by difference between versions of electron of MagicMirror and modules.
 
remove electron of MagicMirror and reinstall with version 1.4.15
```
cd ~/MagicMirror/node_modules
rm -rf electron
cd ..
node install electron@1.4.15
```

After that, rebuild Assistant module
```
cd ~/MagicMirror/modules/MMM-Assistant
npm install --save-dev electron-rebuild
./node_modules/.bin/electron-rebuild --pre-gyp-fix
```
It will take long time.
Use this command to **pull** code from the master branch while working on another branch
```
git pull origin master
```

To **push** branch and its changes to the repo without posting directly to master
```
git push upstream
```

Don't know if this will come up later but in: 
```
/node_modules/@ionic/app-scripts/dist/sass.js
```

I changed:
``` sass
var postcssOptions = {
            to: path_1.basename(sassConfig.outFile),
            map: autoPrefixerMapOptions
        };
```
to:
``` sass
var postcssOptions = {
            from: undefined,
            to: path_1.basename(sassConfig.outFile),
            map: autoPrefixerMapOptions
        };
```

In order to get rid of this error (when starting with `ionic serve -l`):
```
[16:01:50]  sass started ...
Without `from` option PostCSS could generate wrong source map and will not find Browserslist config. Set it to CSS file path or to `undefined` to prevent this warning.
```
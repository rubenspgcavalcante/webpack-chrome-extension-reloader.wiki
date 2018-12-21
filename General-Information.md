## Warnings:
### WCER-W1
**Warning, Chrome Extension Reloader Plugin was not enabled! It runs only on webpack --mode=development** . 

This means that the webpack **[option.mode](https://webpack.js.org/concepts/mode/)** isn't "_development_", and the plugin
will not be included on the building process. To not see this warning, make sure to not
add this plugin on the non development mode, on Webpack configuration.

## Errors:
### WCER-E1
**Background script entry is required.** . 

The error is raised whenever no _background script_ is provided through the plugin options.
Without the background script, Webpack Chrome Extension reloader is unable to access the [extension lifecycle](https://developer.chrome.com/apps/app_lifecycle) through the [chrome.runtime](https://developer.chrome.com/apps/runtime) to execute the proper extension reload.
```js
entry: {
    //...
    background: './background.js' // *This is required
},
//...
plugins: [
    new ChromeExtensionReloader({
      //...
      entries: { 
        // ...
        background: 'background' // *This is required
      }
    })
]
```
If your **extension don't have background script**, at least provide an empty `background.js` on both manifest.json and Webpack plugin config, on **development mode**.
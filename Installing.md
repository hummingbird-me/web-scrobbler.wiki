# Hey there !

## Manual

Want to try this extension before everyone ? Follow these steps to install the extension.

* Clone this repository
* Install dependencies with [npm](https://www.npmjs.com/get-npm) : `npm install`

### Chromium-based browsers (Chrome, Chromium, Vivaldi, etc...)

* Load unpacked extension (see Developer mode in Extensions menu)

### Firefox

#### Nightly / Developer Edition / Non-branded builds

* Set `xpinstall.signatures.required` to `false` (in `about:config`)
* Zip the repository and rename it to `extension.xpi`
* Drag and drop to Firefox

#### All other editions

* [Go to `about:debugging` and click "Load Temporary Add-on"](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Temporary_Installation_in_Firefox)
* Load the `manifest.json` file

## Automatic

You can now use `gulp` by installing devel deps.

It will generate a zip, an xpi and a crx (if a privateKey is specified) file
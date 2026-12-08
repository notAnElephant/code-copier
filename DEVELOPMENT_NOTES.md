# Code Copier #

### Development Note ###
All JS files are packed using Gulp + Browserify + Babelify. To setup Vue which works without webpack, vue template compiler is used. `vue/dist/vue.esm.js` is imported instead of directly importing `vue`.

### Installation ###

* `yarn install`

### Dev Server ###

* `yarn run dev`

### Build Production ###

All the build files can be found in `/dist` folder.

* `yarn run build`

### Debug ###
* Chrome
  1. Go to `chrome://extensions/` page
  2. Enable development mode on upper right coner
  3. Load unpack and select `/dist` folder

* Firefox
  1. Go to `about:debugging#/runtime/this-firefox` page
  2. Choose `Load Temporary Add-on`
  3. Select `manifest.json` inside `/dist` folder

### Release ###

Increase the version in `src/manifest.json` in the release PR. When it reaches
`master`, the **Publish extension** workflow packages the extension and submits
it to both stores for review. A manual run builds downloadable ZIPs by default.
Select **Submit the packages to both stores** to submit an unpublished version
already on `master`. If one store fails, rerun the failed job.

Set the repository Actions variable `CHROME_PUBLISHER_ID` and add the Actions
secrets `CHROME_CLIENT_ID`, `CHROME_CLIENT_SECRET`, `CHROME_REFRESH_TOKEN`,
`AMO_JWT_ISSUER`, and `AMO_JWT_SECRET`. Set up access in the
[Chrome Web Store API guide](https://developer.chrome.com/docs/webstore/using-api/)
and [Mozilla Add-ons Developer Hub](https://addons.mozilla.org/en-US/developers/addon/api/key/).

### Reproduce the Firefox package from source ###

Use Node.js 22.23.2, Yarn Classic 1.22.22, and jq. Run the following in the
extracted source archive. The resulting `dist` directory contains the files
submitted to Mozilla Add-ons.

```sh
yarn install --frozen-lockfile
yarn build
jq '.browser_specific_settings.gecko.id = "raiszoliver@gmail.com.codecopier"' \
  src/manifest.json > dist/manifest.json
```


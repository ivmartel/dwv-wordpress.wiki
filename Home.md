Welcome to the dwv-wordpress wiki!

# links
Plugin page: https://wordpress.org/plugins/dicom-support/ ([support](https://wordpress.org/support/plugin/dicom-support/), 
[code](https://plugins.trac.wordpress.org/browser/dicom-support/))

# wp-env

To test the plugin, [wp-env](https://www.npmjs.com/package/@wordpress/env) is included in the package.json. No need for a global install, a local one is enough and then run from the root of the repo:

```sh
# start the environement
yarn run wp-env start

# stop the environement
yarn run wp-env stop

# clean: reset the database
yarn run wp-env clean

# destroy: destroy everything and start again
yarn run wp-env destroy
```
Some refs: 
 - [get-started-with-wp-env](https://developer.wordpress.org/block-editor/getting-started/devenv/get-started-with-wp-env/)
 - [wp-env.json](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-env/#wp-env-json): (on 03/2024) the doc suggests to use `"core": null` but that did not work for me, what did was to go with named versions (get them at: [wordpress release notes](https://wordpress.org/news/category/releases/), [php versions](https://www.php.net/supported-versions.php))
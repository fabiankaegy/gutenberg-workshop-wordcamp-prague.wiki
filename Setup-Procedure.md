## requirements 
- [node & npm installed](https://nodejs.org)
- a code editor [(We prefer VSCode)](https://code.visualstudio.com)
- a terminal

## Getting started
1. Set up your local wordpress development 
2. Create a new Folder with the name of your block inside of you local plugin folder
3. open this folder in a terminal
4. run `npm init -y` to automatically generate the `package.json` file for your project
5. to install @wordpress/scripts run `npm install @wordpress/scripts` 
6. add the `scripts` snippet to your `package.json`
from [https://www.npmjs.com/package/@wordpress/scripts](https://www.npmjs.com/package/@wordpress/scripts)
```json
"scripts": {
	"build": "wp-scripts build",
	"check-engines": "wp-scripts check-engines",
	"check-licenses": "wp-scripts check-licenses",
	"format:js": "wp-scripts format-js",
	"lint:css": "wp-scripts lint-style",
	"lint:js": "wp-scripts lint-js",
	"lint:md:docs": "wp-scripts lint-md-docs",
	"lint:md:js": "wp-scripts lint-md-js",
	"lint:pkg-json": "wp-scripts lint-pkg-json",
	"packages-update": "wp-scripts packages-update",
	"start": "wp-scripts start",
	"test:e2e": "wp-scripts test-e2e",
	"test:unit": "wp-scripts test-unit-js"
},
```

7. to register the plugin and enqueue all the assets create a file called `index.php` in the root of the plugin.
```php
<?php
/**
 * Plugin Name: Gutenberg Workshop
 * Description: Gutenberg Plugin build for the Gutenberg Workshop at WordCamp Prague.
 * Author: Anja Deubzer & Fabian Kägy
 * Author URI: https://github.com/fabiankaegy/gutenberg-workshop-wordcamp-prague
 * Version: 1.0.0
 *
 * @package gutenberg-workshop
 */

namespace wordcampprague\gutenberg_workshop;

// exit if accessed directly
defined( 'ABSPATH' ) || exit;

add_action( 'init', __NAMESPACE__ . '\register_block_assets' );

/**
 * registering and enqueueing all js files for the gutenberg editor
 */
function register_block_assets() {

	$dir = dirname( __FILE__ );

	$script_asset_path = "$dir/build/index.asset.php";

	$script_asset = include $script_asset_path;

	// wp_register_script($handle, $src, $deps, $version, $in_footer);
	wp_register_script(
		'card-block-javascript',
		plugins_url( '/build/index.js', __FILE__ ),
		$script_asset['dependencies'],
		$script_asset['version'],
		false
	);

	$style_path = '/style.css';
	wp_register_style(
		'card-block-styles',
		plugins_url( $style_path, __FILE__ ),
		[],
		$script_asset['version']
	);

	$editor_style_path = '/editor.css';
	wp_register_style(
		'card-block-editor-styles',
		plugins_url( $editor_style_path, __FILE__ ),
		[],
		$script_asset['version']
	);

	// register_block_type( $blockname, $options );
	register_block_type(
		'wordcampprague/cardblock',
		[
			'editor_style'  => 'card-block-editor-styles',
			'style'         => 'card-block-styles',
			'editor_script' => 'card-block-javascript',
		]
	);

};
```
8. create two css files in the root folder of the plugin. `editor.css` `style.css`
9. create a folder called `src` inside the root of the plugin 
9. In there you need to create a file called `index.js` which will be the entry point to our JavaScript
10. start the build process by running `npm start` in the terminal 
12. your 'plugin' building process should start
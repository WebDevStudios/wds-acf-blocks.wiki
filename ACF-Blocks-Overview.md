If you have the latest version of [Advanced Custom Fields Pro](https://www.advancedcustomfields.com/pro/) - ACF 6.0 is required for this plugin to work correctly - then you can take advantage of our ACF Blocks system. ACF blocks are a great way to visually manage blocks of content throughout your website.

## Available Blocks

- [Accordion](#accordion)
- [Cards (Repeater)](#cards-repeater)
- [Carousel](#carousel)
- [Logo Grid](#logo-grid)
- [Quotes](#quotes)
- [Side-by-Side](#side-by-side)
- [Tabs](#tabs)

## How the Blocks are defined and registered

The blocks in the WDS ACF Blocks plugin use the new (WordPress 5.8 onwards) `block.json` method of registration. This has been supported since ACF 6.0. Learn more details around the parameters of registering and defining block properties here.

## Block Features

Each ACF Block supports the following:

- Background color (using Gutenberg's background color control)
- Text color (using Gutenberg's text color control)
- Inner Blocks (if allowed in the block options)

These options are in addition to native Gutenberg settings like:

- Custom CSS classes
- HTML Anchor (AKA custom element ID)
- Drag-n-Drop sorting

## Creating Gutenberg Blocks with the WDS ACF Blocks plugin

If you’re familiar with creating ACF Field Groups as post meta, you’re 80% of the way to creating a Gutenberg block using ACF. Below, we’ll walk through how to register and create a Gutenberg block with Advanced Custom Fields.

### Registering The Block

In the block's folder (in our case, `/src/blocks/block-name.php`), you’ll need to register your block, along with setting any options for that block that you'd like to enable. We’ll show this example with a single block, but you can see the full file below.

Our script will automatically register your block with WordPress once the build (or watch) process is completed. You can achieve this with `npm run build` or `npm run start` in the root plugin folder.

```
{
	"name": "abs/accordion",
	"title": "Accordion",
	"description": "A block used to show an Accordion.",
	"editorStyle": "file:./editor.css",
	"editorScript": "file:./editor.js",
	"style": "file:./style-script.css",
	"script": "file:./script.js",
	"category": "WDS",
	"icon": "table-row-before",
	"apiVersion": 2,
	"keywords": [ "accordion", "block" ],
	"acf": {
		"mode": "auto",
		"renderTemplate": "accordion.php"
	},
	"supports": {
		"align": false,
		"anchor": true,
		"color": true,
		"customClassName": true,
		"jsx": true
	},
	"example": {
		"attributes": {
			"mode": "preview",
			"data": {
				"_is_preview": "true"
			}
		}
	}
}
```

You’ll notice a custom category in the above snippet: **WDS**. This is registered as part of the plugin and will need to be updated when you customize the plugin for your own use.

Let’s take a look at how all of this comes together.

### The Build

You can see what's in `block.json` and the files in the `/src/blocks/blockname` folder - how does this connect to WordPress to build a block.

Starting in WordPress 5.8, WordPress allows for registration of a block inside `block.json`. This will typically be housed inside a folder that contains all of a block's files. In ACF parlance, this is a ["portable block"](https://gladdy.uk/blog/2022/07/24/creating-portable-acf-blocks/) (though it's not quite as portable as you might hope). All the files in any block's folder should contain all of the elements for it to be compiled, minified and/or "built" - at which point, WordPress will move it to the `/build` folder, with mostly the same structure intact. This is done with the `wp-scripts` NPM package.

### Why is this better?

Now that you've built your block, WordPress will add it as a block to be used within Gutenberg. This new method conveys some advantages - WordPress will now automatically load that block's files _when that block is inserted_ into any given page. The scripts and styles won't be enqueued otherwise - this allows that block's CSS and JS to remain somewhat "scoped" to that block as it will only ever be loaded as needed.

This also allows for a huge benefit in performance, along with the obvious benefit of separation of concerns.

### Styles and Scripts

```
"editorStyle": "file:./editor.css",
"editorScript": "file:./editor.js",
"style": "file:./style-script.css",
"script": "file:./script.js",
```

These are the files that WordPress will enqueue with your registered block. You can have separate styles and scripts for both the front and back-end of WordPress.

For example, `"editorStyle": "file:./editor.css"` will **only** load in the WordPress Admin area. You can also enqueue previously registered scripts with their handle (ie: `'my-super-admin-javascript'`), or a combination of handle/filename. [Read all about it here.](https://developer.wordpress.org/block-editor/reference-guides/block-api/block-metadata/#editor-script)

#### Defining A Category

Adding a custom block category is as easy as hooking into `block_categories_all` ([introduced in WordPress 5.8](https://developer.wordpress.org/reference/hooks/block_categories_all/)). By doing so, we can define a custom category in `block.json` so we can keep our blocks stored away in their own drawer in the Block Menu.

The block category is registered in `/inc/helpers/register-block-category.php`; the code is displayed below.

```
<?php
/**
 * Registers a 'WDS' block category with Gutenberg.
 *
 * @package abs
 */

add_filter(
	'block_categories_all',
	function( $categories ) {

		// Adding a new category.
		$categories[] = array(
			'slug'  => 'WDS',
			'title' => 'WebDevStudios Blocks',
		);

		return $categories;
	}
);
```

Choosing that category is as simple as adding that newly-defined category to your block:

```
"category": "WDS",
```

You can revert to the default by setting it to `"category": "theme",` if you prefer.

## Block Details

### Accordion

The Accordion Block allows for adding several accordion items to a block to be displayed in a single column. By default, only one accordion item can be opened at a time.

### Carousel

The Carousel Block can do everything the Hero can, plus you can create up to 12 slides in a carousel.

### Side-by-Side

The Fifty/Fifty Block allows you to create three different combinations of layouts. Media + Text. Text + Media. Or Text + Text via a WYSIWYG editor and media upload field.

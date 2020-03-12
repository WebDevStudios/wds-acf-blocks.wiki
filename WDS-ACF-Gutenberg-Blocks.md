If you have the latest version of [Advanced Custom Fields Pro](https://www.advancedcustomfields.com/pro/), then you can take advantage of our ACF Content Blocks system. Content blocks are a great way to visually manage blocks of content throughout your website. 

With ACF 5.8, Gutenberg blocks can be built using Advanced Custom Fields for a shorter route from imagining a block to creating a block. Utilizing ACF the same way we used it in previous versions of wd_s, we can now create Gutenberg blocks with a little bit of PHP combined with ACF’s Field Group builder.

## Available Blocks

* [Accordion](#accordion)
* [Call To Action](#call-to-action)
* [Carousel](#carousel)
* [Fifty/Fifty](#fifty-fifty)
* [Hero](#hero)
* [Recent Posts](#recent-posts)
* [Related Posts](#related-posts)

![Available Blocks](https://d.pr/i/FhtDbb+)

## Block Features

Each ACF Content Block supports the following:
* Background media (color, image, or mp4/webm video)
* Font color
* Scheduling

These options are in addition to native Gutenberg settings like:
* Block Width
* Custom CSS classes
* HTML Anchor (AKA custom element ID)
* Drag-n-Drop sorting

### Background Options

A quick screenshot of background options, which come standard with every content block.

![Background Options](https://d.pr/i/88CjVs+)

Backgrounds can be set as color, image, or video. Image and Video come with the option to add an additional slightly transparent overlay for better readability.

As backgrounds are set helper classes are added for each module:
* has-background is added when a color, image, or video is in place.
* color-as-background is added with a color selection.
* video-as-background is added when a video is selected.
* image-as-background is added with an image selection.

### Display Options

A quick screenshot of display options, which come standard with every content block.

![Display Options](https://d.pr/i/0vfDF6+)

The color picker provides access to a specific set of brand colors, defined in `/inc/acf.php` at https://github.com/WebDevStudios/wd_s/blob/master/inc/acf.php#L372 and https://github.com/WebDevStudios/wd_s/blob/master/inc/acf.php#L404.

### Other Options

A quick screenshot of other options, which come standard with every content block.

![Other Options](https://d.pr/i/1Q12ho+)

The Start and End dates allow you to schedule a block to show or to remove, as needed. Driven by the `_s_has_block_expired()` function.

### Block Width
By default, blocks will display full width. This can be changed by using the built-in Gutenberg block width options for each block.

![Block Width](https://d.pr/i/lwVYBa+)

A block can either be:
- Full Width (runs to the edges of the device screen)
- Wide Width (is confined to the parent container)

### Advanced
A quick screenshot of advanced options, which is a core option of each Gutenberg block.

![Advanced Options](https://d.pr/i/cSllOp+)

The HTML Anchor field allows a user to specify the ID of the current block.

The Additional CSS Class allows you to specify a class, or several classes, to be added to your block.

## Creating Gutenberg Blocks with ACF

If you’re familiar with creating ACF Field Groups as post meta, you’re 80% of the way to creating a Gutenberg block using ACF. Below, we’ll walk through how to register and create a Gutenberg block with Advanced Custom Fields.


### Registering The Block

In your theme (in our case, `/inc/acf-gutenberg.php`), you’ll need to register your block types. We’ll show this example with a single block, but you can see the full file [here].

We’ll be hooking into `acf/init` to start. First, we need to define any specific features our blocks should support. In wd_s, we’re setting our alignment options and enabling the ability to add an anchor to each block.

```
function _s_acf_init() {

	$supports = array(
		'align'  => array( 'wide', 'full' ),
		'anchor' => true,
	);

	// Register our Accordion block.
	acf_register_block_type(
		array(
			'name'            => 'wds-accordion',
			'title'           => esc_html__( 'Accordion', '_s' ),
			'description'     => esc_html__( 'A custom set of collapsable accordion items.', '_s' ),
			'render_callback' => '_s_acf_block_registration_callback',
			'category'        => 'wds-blocks',
			'keywords'        => array( 'accordion', 'wds' ),
			'mode'            => 'preview',
			'enqueue_assets'  => '_s_acf_enqueue_accordion_scripts',
			'align'           => 'wide',
			'supports'        => $supports,
		)
	);
}
add_action( 'acf/init', '_s_acf_init' );
```

You’ll notice a couple of callbacks in this function: `_s_acf_block_registration_callback` and `_s_acf_enqueue_accordion_scripts`.

You’ll also notice a custom category: **wds-blocks**.

Let’s take a look at how all of this comes together.

#### _s_acf_block_registration_callback

This tells WordPress where to find the template file for each of our blocks. Because we don’t want to write the same callback function for every single block, we’re pulling the slug of the block and using it as part of our template file name. That way, we can write this code once and have it work for every block. Just remember to name your block the same way you name your template file!

This function also checks to see if our block is expired. If it is, we bail early and don’t display the block at all.

```
/**
 * Our callback function – this looks for the block based on its given name.
 * Name accordingly to the file name!
 *
 * @param array $block The block details.
 * @return void Bail if the block has expired.
 * @author Corey Collins
 */
function _s_acf_block_registration_callback( $block ) {
	// Convert the block name into a handy slug.
	$block_slug = str_replace( 'acf/', '', $block['name'] );

	// If the block has expired, then bail! But only on the frontend, so we can still see and edit the block in the backend.
	if ( ! is_admin() && _s_has_block_expired(
		array(
			'start_date' => strtotime( $block['data']['other_options_start_date'], true ),
			'end_date'   => strtotime( $block['data']['other_options_end_date'], true ),
		)
	) ) {
		return;
	}

	_s_display_expired_block_message();

	// Include our template part.
	if ( file_exists( get_theme_file_path( '/template-parts/content-blocks/block-' . $block_slug . '.php' ) ) ) {
		include get_theme_file_path( '/template-parts/content-blocks/block-' . $block_slug . '.php' );
	}
}
```

#### _s_acf_enqueue_accordion_scripts

We want our blocks to look beautiful on the backend, right? Of course! In this function, we’re loading the CSS file that will drive the styles for our blocks in the editor.

```
/**
 * Enqueues a stylesheet for backend block styles.
 *
 * @return void Bail if we're not in the dashboard.
 * @author Corey Collins
 */
function _s_acf_enqueue_backend_block_styles() {

	if ( ! is_admin() ) {
		return;
	}

	// Enqueue styles here, eventually. And scripts. Need to look at a good way of enqueuing things smartly on the backend without having to enqueue the whole of project.js, for instance.
	wp_enqueue_style( 'wds-gutenberg-blocks', get_template_directory_uri() . '/gutenberg-blocks-style.css', array(), '1.0.0' );
}
```

#### Registering A Category

Adding a custom block category is as easy as hooking into `block_categories`. By doing so, we can register a custom category so we can keep our blocks stored away in their own drawer in the Block Menu.

```
/**
 * Adds a WDS Block category to the Gutenberg category list.
 *
 * @param array  $categories The existing categories.
 * @param object $post The current post.
 * @return array The updated array of categories.
 * @author Corey Collins
 */
function _s_add_block_categories( $categories, $post ) {

	return array_merge(
		$categories,
		array(
			array(
				'slug'  => 'wds-blocks',
				'title' => esc_html__( 'WDS Blocks', '_s' ),
			),
		)
	);
}
add_filter( 'block_categories', '_s_add_block_categories', 10, 2 );
```

#### Additional Helpers

The rest of our `/inc/acf-gutenberg.php` file has some helpers to make our blocks work even more – enqueueing special JS for our carousel, adding our IDs and classes, and checking for block expiration on the backend amongst others. Feel free to check out [the file] to familiarize yourself with what is happening in the background.

## Block Details

### Accordion

The Accordion Block allows for adding several accordion items to a block to be displayed in a single column. By default, only one accordion item can be opened at a time.

![Accordion](https://dl.dropbox.com/s/ldmtuyz3t7i9s2o/Screenshot%202019-04-05%2014.51.25.jpg?dl=0)

### Call To Action

The Call To Action Block can also do everything the Hero can, except it's shorter and is intended to be placed near the footer. You could also integrate this with MailChimp or Aweber codes.

![screenshot](https://dl.dropbox.com/s/3bkk8rq0vkgxexf/Screenshot%202018-06-08%2013.42.16.png?dl=0)

### Carousel

The Carousel Block can do everything the Hero can, plus you can create up to 12 slides in a carousel. 

![Carousel Screenshot](https://dl.dropbox.com/s/jti0ifuwj7lv0qc/Screenshot%202019-04-05%2014.46.43.jpg?dl=0)

### Fifty-Fifty

The Fifty/Fifty Block allows you to create three different combinations of layouts. Media + Text. Text + Media. Or Text + Text via a WYSIWYG editor and media upload field.

![screenshot](https://dl.dropbox.com/s/l8qbha813kfhhdr/Screenshot%202018-06-08%2013.52.11.png?dl=0)

### Hero

The Hero Block displays a big image, video, or color background; along with Title, Text, and a Button.

![screenshot](https://dl.dropbox.com/s/xitgoepniuljwlc/Screenshot%202018-06-08%2013.27.29.png?dl=0)

### Recent Posts

The Recent Posts Block will automatically display recent posts, in a grid format, in descending order, from any post, post type, or taxonomy.

![screenshot 2018-10-26 09 49 50](https://user-images.githubusercontent.com/5230729/47577592-889eb880-d904-11e8-970c-08a30acef259.jpg)

### Related Posts

The Related Posts block allows you to hand curated posts, pages, post types, or taxonomies... and display them in a 3-column grid.

![screenshot 2018-10-26 09 50 10](https://user-images.githubusercontent.com/5230729/47577599-8b011280-d904-11e8-96c4-85ec898410f2.jpg)
This plugin uses [Synchronized JSON](https://www.advancedcustomfields.com/resources/synchronized-json/) to save its field groups. This means that any new field group created is saved in the plugin's `/acf-json/` directory.

By default, this is turned off. Why? Because, if you're using this plugin on a site, we've already created all of the blocks we need to create.

If you're developing on this plugin, you'll need to enable ACF's `save_json` filter to allow for updates and new field groups to be saved in the plugin.

## ACF Save JSON

You can find this functionality at https://github.com/WebDevStudios/wds-acf-blocks/blob/master/inc/hooks.php#L10.

```
/**
 * Specify the location for saving ACF JSON files.
 *
 * @param string $path The path we're saving the files.
 * @return string $path
 * @author Corey Collins
 * @since 1.0
 */
function wds_acf_gutenberg_acf_json_save_point( $path ) {

	// Update the path.
	$path = plugin_dir_path( dirname( __FILE__ ) ) . '/acf-json';

	return $path;
}
// add_filter( 'acf/settings/save_json', 'wds_acf_gutenberg_acf_json_save_point' );
```

## ACF Load JSON

This functionality is always on and can be found at https://github.com/WebDevStudios/wds-acf-blocks/blob/master/inc/hooks.php#L27. This is what enables ACF to load JSON files from the plugin. Without this, none of our field groups would be found. This allows our custom field groups to be loaded while also allowing new field groups to be created for your theme without them being saved in the plugin's `/acf-json/` directory.

```
/**
 * Specify the location for loading ACF JSON files.
 *
 * @param string $paths The paths from which we're loading the files.
 * @return string $paths
 * @author Corey Collins
 * @since 1.0
 */
function wds_acf_gutenberg_acf_json_load_point( $paths ) {

	// Remove original path (optional).
	unset( $paths[0] );

	// Append the new path.
	$paths[] = plugin_dir_path( dirname( __FILE__ ) ) . '/acf-json';

	return $paths;
}
add_filter( 'acf/settings/load_json', 'wds_acf_gutenberg_acf_json_load_point' );
```
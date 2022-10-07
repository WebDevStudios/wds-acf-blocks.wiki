# Blocks

The folder structure for a block is as follows:

```
src/blocks
  blockname
    blockname.php // render template
    block.json // block registration
    editor.js // editor JavaScript
    editor.scss // editor styles (in SCSS, to be compiled on build)
    script.js // frontend scripts
    styles.scss // frontend styles
    tailwind.config.js // Tailwind config; will pull in the theme preset, if one exists
```

All of the above is compiled by WP Scripts and built into the `/build` folder.

## The `/build` folder

**IMPORTANT**: This `/build` folder is _not_ tracked and hence will need to be moved to the server (on deploy or with a CI/CD tool) in order for it to exist on your host.

This folder will exist after you run `npm run build` or `npm run start`. `start` will watch the files and do a continuous build of anything that changes, while `build` will run one time. Inside this folder, you'll find the same folder structure as inside `/src/blocks` but with compiled & minified files inside.

## Functions used inside the Block render partial (`blockname.php`)

```
use function WebDevStudios\abs\print_module;
use function WebDevStudios\abs\print_element;
use function WebDevStudios\abs\get_acf_fields;
use function WebDevStudios\abs\get_formatted_atts;
use function WebDevStudios\abs\get_block_classes;
```

A block will use most (but perhaps not all) of the above functions to render - take a look at [Functions](Functions.md) for more detail.

Put simply, each of the functions will perform a task that is indicated by their names.

- `print_module` will print a module
- `print_element` will print an element
- `get_acf_fields` will return the values of passed in ACF Fields (in the form of an array)
- `get_formatted_atts` will return a string of attributes
- `get_block_classes` will return classes for the block from Gutenberg for the following:
  - `$block['className']`
  - `$block['backgroundColor']`
  - `$block['textColor']`

## Block Previews

Blocks will render a preview of themselves in the Gutenberg block picker, when a block preview image is put into `/assets/images/block-previews/`.

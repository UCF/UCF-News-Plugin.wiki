The **UCF-News-Plugin** provides a standard set of tools for fetching and displaying news stories from [UCF Today](https://www.ucf.edu/news/) on a WordPress site. It comes with a [[widget]] and [[shortcode]] for displaying stories, and several layout options for displaying them. Additional layouts can be added via code in the `functions.php` file or could be bundled in an additional plugin for distribution; see the [layout development page](https://github.com/UCF/UCF-News-Plugin/wiki/Custom-Layouts) for more information on developing layouts.

## Installation Requirements

Currently, the plugin does not have any plugin or javascript dependencies. Any dependencies for layouts should either be handled in the theme or bundled together with (or included by) a separate plugin.

### Optional Dependencies

Currently, all the layouts included in the plugin for the `[ucf-news-feed]` shortcode require no additional dependencies.  However, the `classic` layout for the `[ucf-external-stories]` and `[ucf-statements]` shortcodes (documentation to come) utilize classes from the [Athena Framework](https://ucf.github.io/Athena-Framework/) and do not have default styles provided by the plugin. If using an Athena based WordPress theme, these layouts will have styles associated with the framework. If not using an Athena based theme, styles will need to be provided using the general classes assigned to each element in the layout.

To install the plugin:

1. Upload the (unzipped) [plugin project] to the `/wp-content/plugins/` directory.
2. Activate the plugin through the "Plugins" screen in the admin screen of your site.
3. Configure the plugin in the "UCF News Settings" page found at `Settings > UCF News` in the admin screen.

## Configuration Options

**UCF News Feed URL**: The base URL of the [UCF News](https://www.ucf.edu/news/) JSON feed.

**Include CSS**: When checked, the `ucf-news.min.css` file included with the plugin will be included on pages using the widget or shortcode.

**Fallback Image**: The classic layout includes an image next to each story. If an image is not available from the feed, this fallback image will be used. If no image is provided, the image tag will not be output, which could potentially result in some awkward layouts.
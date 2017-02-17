The **UCF-News-Plugin** comes with a prebuilt shortcode for displaying news lists within a content block. The options for the shortcode are very similar to those of the [widget](https://github.com/UCF/UCF-News-Plugin/wiki/Widget).

## Basic Usage

To include a news list with the default options, simply add `[ucf-news-feed]` to the content editor of the page or post you'd like the articles listed on.

## Available Options

It is possible to override some of the default settings by adding attributes to the shortcode. For example, if you wanted to list 5 articles instead of the default 3, you would update the `limit` attribute:

```
[ucf-news-feed limit="5"]
```

All of the attributes available have defaults that will be used if they're not overridden.

| _Option_ | _Description_ | _Default_ |
| -------- | ------------- | --------- |
| Title | The title that is displayed above the news list | News |
| Select Layout | The layout to use to display the news list* | classic |
| Filter by sections | Allows you to filter the results by section. Enter the section slug** | Blank (Will return articles from all sections) |
| Filter by topics | Allows you to filter the results by topic. Enter the topic slug** | Blank (Will return articles from all topics) |
| Limit Results | The number of articles to display | 3 |
| Offset Results | The number of articles to skip in the feed. For example, set to 1 to skip the first article. | 0 |
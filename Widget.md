The **UCF-News-Plugin** comes with a prebuilt widget for adding a news feed to a sidebar area. The widget comes with a number of parameters that can be set, and a set of defaults that are applied.

## Options

If you browse to `Appearance > Widgets` and drag the "UCF News Widget" into your sidebar, you will see the following set of options:

[[images/news-widget-image.png]]

| _Option_ | _Description_ | _Default_ |
| -------- | ------------- | --------- |
| Title | The title that is displayed above the news list | News |
| Select Layout | The available layouts for displaying articles* | Classic Layout |
| Filter by sections | Allows you to filter the results by section** | Blank (Will return articles from all sections) |
| Filter by topics | Allows you to filter the results by topic** | Blank (Will return articles from all topics) |
| Limit Results | The number of articles to display | 3 |
| Offset Results | The number of articles to skip in the feed. For example, set to 1 to skip the first article. | 0 |

\* You can see the available layouts for listing events on the [Included Layouts](https://github.com/UCF/UCF-News-Plugin/wiki/Included-Layouts) page. You can also create [Custom Layouts](https://github.com/UCF/UCF-News-Plugin/wiki/Custom-Layouts) if the included layouts don't work for you.

\*\* If you're unsure of what to put here, browse to the section or topic page and copy the portion of the url immediately following either `/section/` or `/topic/`. For example, if you want to pull only stories from the "Sports" section, browser to the Sports page (http://today.ucf.edu/section/sports/). The slug of the section "Sports" is "sports".

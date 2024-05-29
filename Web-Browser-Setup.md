# Firefox

## Allow Custom Search Engines
To enable manual entry of custom search engines, open enter `about:config` in the URL bar, and then search for the `browser.urlbar.update2.engineAliasRefresh` setting.  By default, this setting will not exist, so click the `+` "Plus" button to add it.

## Google Web Search Engine
By default, the Google search results page includes a variety of "extra" information such as promoted search results, suggested YouTube videos, and (as of Spring 2024) AI-generated summaries.  Thankfully, the Google "Web" search results are most similar to the old-school search I prefer.

To make a custom search engine for Google Web, open Firefox settings, then click the "Search" panel on the left.  In the `"Search Shortcuts"` section:
1. click the `Add` button
2. enter a name for the search engine (e.g. "Google Web") 
3. enter this URL for the `Engine URL` value:
```
https://www.google.com/search?q=%s&udm=14
```
4. enter an `Alias` value (e.g. "@gg")
5. click the `Add Engine` button

![Adding Custom Search Engine](images/firefox_search01.jpg)

***
To access the custom search engine, simply type in the URL bar your `Alias` for the search engine followed by a space, then the search query.
```
@gg local weather
```

```
@gg sports news
```
You can also make any search engine, including the custom `Google Web` engine shown above, your default search engine used when typing a non-URL string in Firefox's URL bar.
1. open Firefox's search settings (`about:preferences#search` in the URL bar or navigating to `Settings > Search`)
2. in `Default Search Engine` pull-down menu, select the desired search engine

![Setting Default Search Engine](images/firefox_search02.jpg)
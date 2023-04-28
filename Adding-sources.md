## Adding a Source to the App
To add a source to the app, you will need to know the URL of the RSS feed. Common examples of RSS feed URLs include:

* website.com/feed
* website.com/rss
* website.com/rss.xml

The app can automatically search for the most common URLs, so you can input the base URL and let the app find the correct one.
However, you may achieve better results by finding the feed URL yourself.

## Finding the RSS Feed URL
To find the RSS feed URL, you can try the following:

1. Look for a link to the RSS feed on the website. This is usually located in the header or footer of the website.
2. Search the feed from Google.
3. View the page source code in your web browser's developer tools and search for the RSS feed URL. Look for the <link> tag with a type="application/rss+xml" attribute.
4. If a page uses WordPress, a common rss url is website.com/feed.

## Adding the Source
Once you have the RSS feed URL, you can add the source to the app. 
You can leave the source name field empty if you want, and it will be autofilled from the source host's HTML <title> element
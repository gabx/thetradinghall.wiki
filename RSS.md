


http://www.xul.fr/en-xml-rss.html
https://github.com/lkiesow/python-feedgen


http://www.makeuseof.com/tag/how-to-create-an-rss-feed-for-your-site-from-scratch/

An RSS feed for your site is essentially an XML file.

To create an RSS feed, you start off the RSS file as follows:

Diff between atom/rss format


#### ATOM ####
Atom is the name of an XML-based Web content and metadata syndication format, and an application-level protocol for publishing and editing Web resources belonging to periodically updated websites.

Atom is a relatively recent spec and is much more robust and feature-rich than RSS. For instance, where RSS requires descriptive fields such as title and link only in item breakdowns, Atom requires these things for both items and the full Feed.


#######  BASIC RSS STATIC FILE #############

<?xml version="1.0" encoding="utf-8"?>
<rss version="2.0">

<channel>    <----- open a channel tag which will contain all info
<title>MakeUseOf RSS Feed</title>
<link>http://www.makeuseof.com/</link>
<description>Cool Websites, Software and Internet Tips</description>

Next up we have the actual content of the RSS feed that will be displayed as distinct entries when viewed using a feed reader. Each entry is contained within a pair of <item></item> and must have the following content at least:

<item>
  <title>Entry Title</title>
  <link>Link to the entry</link>
  <guid>http://example.com/item/123</guid>
  <pubDate>Sat, 9 Jan 2010 16:23:41 GMT</pubDate>
  <description>[CDATA[ This is the description. ]]</description>
</item>

</channel>     <----- close
</rss>         <------ close

############################################

Now, let's make the feed dynamic.
All we are going to do is to fetch the entries from the database and insert them into appropriate tags




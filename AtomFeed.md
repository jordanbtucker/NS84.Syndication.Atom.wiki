Atom is an XML-based document format that describes lists of related information
known as "feeds". Feeds are composed of a number of items, known as "entries",
each with an extensible set of attached metadata. For example, each entry has a
title. The primary use case that Atom addresses is the syndication of Web
content such as weblogs and news headlines to Web sites as well as directly to
user agents.

An Atom Feed Document is a representation of an Atom feed, including metadata
about the feed, and some or all of the entries associated with it. Its root is
the atom:feed element represented by **AtomFeed**. The "atom:feed" element is
the document (i.e., top-level) element of an Atom Feed Document, acting as a
container for metadata and data associated with the feed. Its element children
consist of metadata elements followed by zero or more atom:entry child elements
represented by [AtomEntry](AtomEntry)

The following example demonstrates how to create a brief, single-entry Atom Feed
Document.

```cs
AtomFeed feed = new AtomFeed("urn:uuid:60a76c80-d399-11d9-b93C-0003939e0af6",
                             "Example Feed",
                             new DateTime(2003, 12, 13, 18, 30, 2, DateTimeKind.Utc));
feed.Add(new AtomLink("http://example.org/"));
feed.Add(new AtomAuthor("John Doe"));

AtomEntry entry = new AtomEntry("urn:uuid:1225c695-cfb8-4ebb-aaaa-80da344efa6a",
                                "Atom-Powered Robots Run Amok",
                                new DateTime(2003, 12, 13, 18, 30, 2, DateTimeKind.Utc));
entry.Add(new AtomLink("http://example.org/2003/12/13/atom03"));
entry.Summary = "Some text.";
feed.Add(entry);

feed.Save("feed.xml");
```

```xml
<?xml version="1.0" encoding="utf-8"?>
<feed xmlns="http://www.w3.org/2005/Atom">
  <id>urn:uuid:60a76c80-d399-11d9-b93C-0003939e0af6</id>
  <title>Example Feed</title>
  <updated>2003-12-13T18:30:02Z</updated>
  <generator uri="http://nerdsince1984.com" version="1.0">
    NS84.Syndication.Atom</generator>
  <link href="http://example.org/" />
  <author>
    <name>John Doe</name>
  </author>
  <entry>
    <id>urn:uuid:1225c695-cfb8-4ebb-aaaa-80da344efa6a</id>
    <title>Atom-Powered Robots Run Amok</title>
    <updated>2003-12-13T18:30:02Z</updated>
    <link href="http://example.org/2003/12/13/atom03" />
    <summary>Some text.</summary>
  </entry>
</feed>
```

## Members

### Constructors

#### AtomFeed([AtomId](AtomId), [AtomTitle](AtomTitle), [AtomUpdated](AtomUpdated))

According to the Atom standard, an atom:feed element requires one child atom:id
element and one atom:title element, represented by [AtomId](AtomId) and
[AtomTitle](AtomTitle) respectively. These types can be implicitly converted, or
coerced, from a [string](System.String). An atom:feed element also requires one
child atom:updated element, represented by [AtomUpdated](AtomUpdated), which can
be coerced from a [DateTime](System.DateTime). This makes it possible to
construct an **AtomFeed** using two **strings** and a **DateTime** instead of
constructing an **AtomId**, an **AtomTitle**, and an **AtomUpdated**.

[System.String]: https://msdn.microsoft.com/en-us/library/system.string(v=vs.110).aspx
[System.DateTime]: https://msdn.microsoft.com/en-us/library/system.datetime(v=vs.110).aspx

The following example demonstrates the benefits of using type coercion.

```cs
// The following code
AtomFeed feed1 = new AtomFeed("http://example.org/feed",
                              "Example Feed",
                              DateTime.UtcNow);

// is equivalent to
AtomFeed feed2 = new AtomFeed(new AtomId("http://example.org/feed"),
                              new AtomTitle("Example Feed"),
                              new AtomUpdated(DateTime.UtcNow));
```
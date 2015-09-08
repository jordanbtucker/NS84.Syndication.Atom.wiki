The "atom:content" element either contains or links to the content of the entry.
**AtomOutOfLineContent** represents an atom:content element that links to the
content of the entry. For documentation on managing contained content, see
[AtomInlineContent](AtomInlineContent).

The following examples demonstrate how to create different types of out-of-line
content.

```cs
AtomOutOfLineContent text = new AtomOutOfLineContent(
  "http://example.org/text-content.txt", "text/plain");

AtomOutOfLineContent html = new AtomOutOfLineContent(
  "http://example.org/html-content.htm", "text/html");

AtomOutOfLineContent xhtml = new AtomOutOfLineContent(
  "http://example.org/xhtml-content.htm", "application/xhtml+xml");

AtomOutOfLineContent jpeg = new AtomOutOfLineContent(
  "http://example.org/jpeg-content.jpg", "image/jpeg");

Console.WriteLine(text.ToXml());
Console.WriteLine(html.ToXml());
Console.WriteLine(xhtml.ToXml());
Console.WriteLine(jpeg.ToXml());
```

Output (formatted for display)

```xml
<content type="text/plain"
         src="http://example.org/text-content.txt"
         xmlns="http://www.w3.org/2005/Atom" />
<content type="text/html"
         src="http://example.org/html-content.htm"
         xmlns="http://www.w3.org/2005/Atom" />
<content type="application/xhtml+xml"
         src="http://example.org/xhtml-content.htm"
         xmlns="http://www.w3.org/2005/Atom" />
<content type="image/jpeg"
         src="http://example.org/jpeg-content.jpg"
         xmlns="http://www.w3.org/2005/Atom" />
```

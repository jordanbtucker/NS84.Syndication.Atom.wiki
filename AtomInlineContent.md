The "atom:content" element either contains or links to the content of the entry.
**AtomInlineContent** represents an atom:content element that contains the
content of the entry. For documentation on managing linked content, see
[AtomOutOfLineContent](AtomOutOfLineContent).

The following examples demonstrate how to create different types of inline
content.

```cs
AtomInlineContent text = new AtomInlineContent(
  "This content is represented by plain text.", "text");

AtomInlineContent html = new AtomInlineContent(
  "<p>This content is represented by <strong>HTML</strong>.</p>", "html");

XNamespace xhtmlns = "http://www.w3.org/1999/xhtml";
AtomInlineContent xhtml = new AtomInlineContent(
  new XElement(xhtmlns + "div",
    new XElement(xhtmlns + "p",
      "This content is represented by XHTML.")).ToString(),
  "xhtml");

AtomInlineContent jpeg = new AtomInlineContent(
  Convert.ToBase64String(File.ReadAllBytes("rss.jpg"),
                         Base64FormattingOptions.InsertLineBreaks),
  "image/jpeg");

Console.WriteLine(text.ToXml());
Console.WriteLine(html.ToXml());
Console.WriteLine(xhtml.ToXml());
Console.WriteLine(jpeg.ToXml());
```

Output (formatted for display)

```xml
<content type="text" xmlns="http://www.w3.org/2005/Atom">This content is
  represented by plain text.</content>
<content type="html" xmlns="http://www.w3.org/2005/Atom">&lt;p&gt;This content
  is represented by &lt;strong&gt;HTML&lt;/strong&gt;.&lt;/p&gt;</content>
<content type="xhtml" xmlns="http://www.w3.org/2005/Atom">
  <div xmlns="http://www.w3.org/1999/xhtml">
    <p>This content is represented by XHTML.</p>
  </div>
</content>
<content type="image/jpeg" xmlns="http://www.w3.org/2005/Atom">
  /9j/4AAQSkZJRgABAgAAZABkAAD/7AARRHVja3kAAQAEAAAAUAAA/+4ADkFkb2JlAGTAAAAAAf/b
  AIQAAgICAgICAgICAgMCAgIDBAMCAgMEBQQEBAQEBQYFBQUFBQUGBgcHCAcHBgkJCgoJCQwMDAwM
  DAwMDAwMDAwMDAEDAwMFBAUJBgYJDQsJCw0PDg4ODg8PDAwMDAwPDwwMDAwMDA8MDAwMDAwMDAwM
  DAwMDAwMDAwMDAwMDAwMDAwM/8AAEQgAEAAQAwERAAIRAQMRAf/EAGwAAQEBAAAAAAAAAAAAAAAA
  AAUGCAEAAwEAAAAAAAAAAAAAAAAABAUHARAAAQMEAQUBAQAAAAAAAAAAAQIEBhESAwUAITFBEwdh
  FBEAAgEDBAMBAQAAAAAAAAAAAQIEETEDACFBBRIiMsFS/9oADAMBAAIRAxEAPwDcUEhOnmEd2Erm
  2nkj528f51PZvr8mFzjxWpQonO1N2S1FaqUE9u3bkVhxMU2O8iUmU+xrlSjBbfSfVBckC1tWzsuw
  ywZCR4r4gAopiYFSb/L/ADU8Am99DzWOOPl7nXvWLzG6wPUf1xeTswEpypTSi0EVtWmoqmvT9B4i
  ndZJ6uQmRMnkh9seRbMPwjkfmmPXTsXbYnR0ow9XRrg/oPB01oJjpvmOmUDg2TP6Cw2WIOm99rYt
  EWe5vnxXgEkBQoU1qQQeH9dMXq1aq5FlLk339Cm1VYV3rvxyCDoOb1+Ttsg9kaMyGn9ee9GU0245
  4IpqYnP0HQTvT7aAxLVbN49dy3Fs4E1DdKfVgdYaO2xos2J9qlqSkdPPjjeTLjy8LxsCnfL5YxSw
  Yey32HlUgDbW9d1meBlSXIdQBhKZTW5U+jW3PjQE31//2Q==</content>
```

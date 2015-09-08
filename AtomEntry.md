The "atom:entry" element represents an individual entry, acting as a container
for metadata and data associated with the entry.  This element can appear as a
child of the atom:feed element, or it can appear as the document (i.e.,
top-level) element of a stand-alone Atom Entry Document.

The following example demonstrates how to create an Atom Entry Document.

```cs
AtomEntry entry = new AtomEntry(
    "urn:uuid:1225c695-cfb8-4ebb-aaaa-80da344efa6a",
    "Atom-Powered Robots Run Amok",
    new DateTime(2003, 12, 13, 18, 30, 2, DateTimeKind.Utc));
entry.Add(new AtomLink("http://example.org/2003/12/13/atom03"));
entry.Summary = "Some text.";

entry.Save("entry.xml");
```

entry.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<entry>
  <id>urn:uuid:1225c695-cfb8-4ebb-aaaa-80da344efa6a</id>
  <title>Atom-Powered Robots Run Amok</title>
  <updated>2003-12-13T18:30:02Z</updated>
  <link href="http://example.org/2003/12/13/atom03" />
  <summary>Some text.</summary>
</entry>
```

## Constructors

### AtomEntry([AtomId](AtomId), [AtomTitle](AtomTitle), [AtomUpdated](AtomUpdated))

According to the Atom standard, an atom:entry element requires one child atom:id
element and one atom:title element, represented by [AtomId](AtomId) and
[AtomTitle](AtomTitle) respectively. These types can be implicitly converted, or
coerced, from a [string](System.String). An atom:entry element also requires one
child atom:updated element, represented by [AtomUpdated](AtomUpdated), which can
be coerced from a [DateTime](System.DateTime). This makes it possible to
construct an **AtomEntry** using two **strings** and a **DateTime** instead of
constructing an **AtomId**, an **AtomTitle**, and an **AtomUpdated**.

The following example demonstrates the benefits of using type coercion.

```cs
// The following code
AtomEntry entry1 = new AtomEntry("http://example.org/entry",
                                 "Example Entry",
                                 DateTime.UtcNow);

// is equivalent to
AtomEntry entry2 = new AtomEntry(new AtomId("http://example.org/entry"),
                                 new AtomTitle("Example Entry"),
                                 new AtomUpdated(DateTime.UtcNow));
```

[System.String]: https://msdn.microsoft.com/en-us/library/system.string(v=vs.110).aspx
[System.DateTime]: https://msdn.microsoft.com/en-us/library/system.datetime(v=vs.110).aspx

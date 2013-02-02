#summary Curve - Dictionary with twists.
#sidebar TableOfContents

= Introduction =

Curve is a Dictionary like structure implemented with [http://msdn.microsoft.com/en-us/library/system.collections.ilist.aspx IList] interface instead.
Rather than `KeyvaluePair` this structure uses [Association] for added flexibility.
Another benefit that this structure can be `XMLSerialized` in contrast to `Dictionary`.

Typical application would be for storing chart curve points, hence the name.
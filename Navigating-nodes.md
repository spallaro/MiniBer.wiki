By index, or by a path of indexes:

```csharp
Node integer = nodes[4].Nodes![0].Nodes![0]; // the INTEGER inside the SEQUENCE inside [PRIVATE 1]
Node? same = nodes.SearchPath(4, 0, 0);      // the same node; null if an index doesn't exist
```

By tag. `Search(Tag)` compares class and number; `Search(int)` compares the number only, whatever the class; `Search(byte[])` compares the identifier octets as they are. With `recursive: true` the inner nodes are searched too, in document order.

```csharp
Nodes ones = nodes.Search(0x01);                         // [UNIVERSAL 1] and [PRIVATE 1]
Nodes private2 = nodes.Search(identifierOctects: [0xDF, 0x02]); // [PRIVATE 2]; also nodes[0xDF, 0x02]
Nodes integers = nodes.Search(Tag.Integer, recursive: true);    // the INTEGER, at depth 3
Nodes private1 = nodes.Search(Classes.Private, 1);             // [PRIVATE 1]
Node? first = nodes.First(Tag.Context(26));                    // the first [26], or null

// Every node, depth-first in document order (7 for the data above).
foreach (Node n in nodes.Descendants()) { /* ... */ }
```

Searches return new `Nodes` lists, empty if nothing matches; the nodes themselves are not copied.

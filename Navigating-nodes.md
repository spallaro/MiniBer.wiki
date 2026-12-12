*Names are written as in C#. In JavaScript and TypeScript they are the same with a small initial, and what differs is said where it does: see [JavaScript and TypeScript](JavaScript-and-TypeScript).*

By index, or by a path of indexes:

**C#**

```csharp
Node integer = nodes[4].Nodes![0].Nodes![0]; // the INTEGER inside the SEQUENCE inside [PRIVATE 1]
Node? same = nodes.SearchPath(4, 0, 0);      // the same node; null if an index doesn't exist
```

**JavaScript / TypeScript**

```ts
const integer = nodes.get(4).nodes.get(0).nodes.get(0); // the INTEGER inside the SEQUENCE inside [PRIVATE 1]
const same = nodes.searchPath(4, 0, 0);                 // the same node; null if an index doesn't exist
```

By tag. `Search(Tag)` compares class and number; `Search(int)` compares the number only, whatever the class; `Search(byte[])` compares the identifier octets as they are. With `recursive: true` the inner nodes are searched too, in document order. In JavaScript `search` takes a tag, a number, or the octets as a `Uint8Array` or an array of numbers, and `true` as its second argument for the inner nodes; the class and the number together are given as a tag, and there is no index by octets.

**C#**

```csharp
Nodes ones = nodes.Search(0x01);                         // [UNIVERSAL 1] and [PRIVATE 1]
Nodes private2 = nodes.Search(identifierOctects: [0xDF, 0x02]); // [PRIVATE 2]; also nodes[0xDF, 0x02]
Nodes integers = nodes.Search(Tag.Integer, recursive: true);    // the INTEGER, at depth 3
Nodes private1 = nodes.Search(Classes.Private, 1);             // [PRIVATE 1]
Node? first = nodes.First(Tag.Context(26));                    // the first [26], or null

// Every node, depth-first in document order (7 for the data above).
foreach (Node n in nodes.Descendants()) { /* ... */ }
```

**JavaScript / TypeScript**

```ts
const ones = nodes.search(0x01);                            // [UNIVERSAL 1] and [PRIVATE 1]
const private2 = nodes.search([0xDF, 0x02]);                // [PRIVATE 2]
const integers = nodes.search(Tag.integer, true);           // the INTEGER, at depth 3
const private1 = nodes.search(new Tag(Classes.Private, 1)); // [PRIVATE 1]
const first = nodes.first(Tag.context(26));                 // the first [26], or null

// Every node, depth-first in document order (7 for the data above).
for (const n of nodes.descendants()) { /* ... */ }
```

Searches return new `Nodes` lists, empty if nothing matches; the nodes themselves are not copied.

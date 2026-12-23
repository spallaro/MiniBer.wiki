*Names are written as in C#. In JavaScript, TypeScript and Dart they are the same with a small initial; in Go they are those of the package `miniber`, and what can fail returns an `error`. What differs is said where it does: see [JavaScript and TypeScript](JavaScript-and-TypeScript), [Go](Go) and [Dart](Dart).*

Some protocols put a whole encoding inside an OCTET STRING: X.509 extensions do (`extnValue`). The decoder doesn't look into primitive values, because their contents are not always TLVs. `TryParseSubNodes` tries, and gives the nodes it finds:

**C#**

```csharp
Node extnValue = Decoder.Decode([0x04, 0x05, 0x30, 0x03, 0x02, 0x01, 0x07])[0]; // OCTET STRING { SEQUENCE { 7 } }

bool parsed = extnValue.TryParseSubNodes(out Nodes? inner); // true: inner holds the SEQUENCE
int value = inner![0].Nodes![0].ReadInt32();                // 7
```

**JavaScript / TypeScript**

```ts
const extnValue = decode(Uint8Array.of(0x04, 0x05, 0x30, 0x03, 0x02, 0x01, 0x07)).get(0); // OCTET STRING { SEQUENCE { 7 } }

const inner = extnValue.tryParseSubNodes();              // the nodes: inner.get(0) is the SEQUENCE
const value = inner.get(0).nodes.get(0).readInt32();     // 7
```

**Go**

```go
nodes, err := miniber.Decode([]byte{0x04, 0x05, 0x30, 0x03, 0x02, 0x01, 0x07}, 0)
extnValue := nodes.At(0) // OCTET STRING { SEQUENCE { 7 } }

inner, parsed := extnValue.TryParseSubNodes(0)      // true: inner holds the SEQUENCE
value, err := inner.At(0).Nodes().At(0).ReadInt32() // 7
```

**Dart**

```dart
final nodes = decode(Uint8List.fromList([0x04, 0x05, 0x30, 0x03, 0x02, 0x01, 0x07]));
final extnValue = nodes[0]; // OCTET STRING { SEQUENCE { 7 } }

final inner = extnValue.tryParseSubNodes();     // the SEQUENCE; null if the contents are not TLVs
final value = inner![0].nodes![0].readInt32();  // 7
```

It returns `false`, with `null` nodes, when the contents are not valid TLVs; nothing is logged. In JavaScript and in Dart `tryParseSubNodes()` returns the nodes, or `null`; in Go `TryParseSubNodes(options)` returns the nodes and whether they were found. The node itself is not changed: `extnValue.Nodes` is still `null`. The contents are read where they are, in the data the node already refers to, without copying them. `TryParseSubNodes(options, out nodes)` (JavaScript: `tryParseSubNodes(options)`) takes the same `DecodeOptions` as `Decode`.

For contents that come from the outside, give also the limits of `Decode`: `TryParseSubNodes(options, maxDepth, maxNodes, out nodes)` (JavaScript and Dart: `tryParseSubNodes(options, maxDepth, maxNodes)`). Without them the contents are read with the default depth and with no limit on the number of nodes, whatever limits the outer data was decoded with. In Go, `miniber.Decoder{MaxDepth: 16, MaxNodes: 10_000}.DecodeContents(node)` reads the contents with the limits of the decoder, and returns the error instead of `false`.

To change the inner value, build the OCTET STRING again from the changed nodes:

**C#**

```csharp
Node changed = extnValue.WithContents(Encoder.Encode(inner[0].WithNodes(Node.Integer(8))));
// 04 05 30 03 02 01 08
```

**JavaScript / TypeScript**

```ts
const changed = extnValue.withContents(encode(inner.get(0).withNodes(Node.integer(8))));
// 04 05 30 03 02 01 08
```

**Go**

```go
contents, err := inner.At(0).WithNodes(miniber.NewInt(8)).Encode(miniber.DER)
changed := extnValue.WithContents(contents)
// 04 05 30 03 02 01 08
```

**Dart**

```dart
final contents = inner[0].withNodes([Node.integer(8)]).encode();
final changed = extnValue.withContents(contents);
// 04 05 30 03 02 01 08
```

*Names are written as in C#. In JavaScript, TypeScript and Dart they are the same with a small initial; in Go they are those of the package `miniber`, and what can fail returns an `error`. What differs is said where it does: see [JavaScript and TypeScript](JavaScript-and-TypeScript), [Go](Go) and [Dart](Dart).*

`Decoder.Decode` (JavaScript and Dart: the function `decode`; Go: the function `miniber.Decode`, which returns the nodes and an `error`) reads all the TLVs in the data and returns them as a `Nodes` list, which is read-only:

| | C# | JavaScript / TypeScript | Go | Dart |
|---|----|-------------------------| --- | --- |
| The data | `byte[]` | `Uint8Array` (a `Buffer` of Node.js is one) | `[]byte` | `Uint8List` |
| A node of the list | `nodes[0]`; beyond the end it throws | `nodes.get(0)`; beyond the end it is `undefined` | `nodes.At(0)`; beyond the end it is `nil` | `nodes[0]`; beyond the end it throws |
| How many | `nodes.Count` | `nodes.length` | `nodes.Len()` | `nodes.length` |
| All of them | `foreach`, LINQ | `for...of`, `[...nodes]`, `nodes.toArray()` | `for node := range nodes.All()`, `nodes.Slice()` | `for (final node in nodes)`, and what a `List` has |

**C#**

```csharp
byte[] data = [
    0x01, 0x01, 0xFF,                        // ELEMENT #1
    0x9F, 0x1A, 0x02, 0x12, 0x34,            // ELEMENT #2
    0x5C, 0x00,                              // ELEMENT #3
    0xDF, 0x02, 0x81, 0x02, 0xAB, 0xCD,      // ELEMENT #4
    0xE1, 0x05, 0x30, 0x03, 0x02, 0x01, 0x01 // ELEMENT #5
];

Nodes nodes = Decoder.Decode(data);
```

**JavaScript / TypeScript**

```ts
const data = Uint8Array.of(
    0x01, 0x01, 0xFF,                        // ELEMENT #1
    0x9F, 0x1A, 0x02, 0x12, 0x34,            // ELEMENT #2
    0x5C, 0x00,                              // ELEMENT #3
    0xDF, 0x02, 0x81, 0x02, 0xAB, 0xCD,      // ELEMENT #4
    0xE1, 0x05, 0x30, 0x03, 0x02, 0x01, 0x01 // ELEMENT #5
);

const nodes = decode(data);
```

**Go**

```go
data := []byte{
    0x01, 0x01, 0xFF,                         // ELEMENT #1
    0x9F, 0x1A, 0x02, 0x12, 0x34,             // ELEMENT #2
    0x5C, 0x00,                               // ELEMENT #3
    0xDF, 0x02, 0x81, 0x02, 0xAB, 0xCD,       // ELEMENT #4
    0xE1, 0x05, 0x30, 0x03, 0x02, 0x01, 0x01, // ELEMENT #5
}

nodes, err := miniber.Decode(data, 0)
```

**Dart**

```dart
final data = Uint8List.fromList([
  0x01, 0x01, 0xFF, // ELEMENT #1
  0x9F, 0x1A, 0x02, 0x12, 0x34, // ELEMENT #2
  0x5C, 0x00, // ELEMENT #3
  0xDF, 0x02, 0x81, 0x02, 0xAB, 0xCD, // ELEMENT #4
  0xE1, 0x05, 0x30, 0x03, 0x02, 0x01, 0x01, // ELEMENT #5
]);

final nodes = decode(data);
```

Parsed nodes:

| Tag | TagNumber | IdentifierOctets | Class | ContentType | LengthOctets | Length | Contents | Offset |
|-----|-----------|------------------|-------|-------------|--------------|--------|----------|--------|
| `[UNIVERSAL 1]` | 0x01 | `01` | Universal | Primitive | `01` | 1 | `FF` | 0 |
| `[26]` | 0x1A | `9F 1A` | ContextSpecific | Primitive | `02` | 2 | `12 34` | 3 |
| `[APPLICATION 28]` | 0x1C | `5C` | Application | Primitive | `00` | 0 | | 8 |
| `[PRIVATE 2]` | 0x02 | `DF 02` | Private | Primitive | `81 02` | 2 | `AB CD` | 10 |
| `[PRIVATE 1]` | 0x01 | `E1` | Private | Constructed | `05` | 5 | `30 03 02 01 01` | 16 |

Constructed nodes are decoded recursively: `nodes[4].Nodes` holds the SEQUENCE, and its `Nodes` the INTEGER. Primitive nodes are not looked into (see [chapter 4](Encodings-inside-OCTET-STRINGs)).

Overloads (C#):

| Call | Meaning |
|------|---------|
| `Decode(data)` | Any BER. |
| `Decode(data, options)` | With `DecodeOptions`: `RequireDer` or `RequireCer` ([chapter 6](Strict-DER-and-CER)), `NoData` ([chapter 7](Data-without-contents)). |
| `Decode(data, options, maxDepth)` | With a nesting limit other than `Decoder.DefaultMaxDepth` (64, [chapter 8](Untrusted-data-and-errors)). |
| `Decode(data, options, maxDepth, maxNodes)` | Also with a limit on the number of nodes ([chapter 8](Untrusted-data-and-errors)). |
| `Decode(data, offset, count, options)` | A part of an array; with `maxDepth` and `maxNodes` too. Offsets of the nodes are counted from the start of the part. |
| `Decode(memory, options)` | A `ReadOnlyMemory<byte>` (.NET 6 and later); with `maxDepth` and `maxNodes` too. |

The options are flags, in the four libraries: several are given together with `|`, as in `DecodeOptions.RequireDer | DecodeOptions.NoCopy`. All can be combined, except `RequireDer` with `RequireCer` ([chapter 6](Strict-DER-and-CER)).

In JavaScript and TypeScript there is one function. Its second argument is the options, or an object with the options and the limits; a part of an array is a `subarray` of it, and the offsets of the nodes are counted from its start:

```ts
const der = Uint8Array.of(0x30, 0x06, 0x02, 0x01, 0x05, 0x01, 0x01, 0xFF); // SEQUENCE { INTEGER 5, BOOLEAN TRUE }

decode(der);                                                                        // any BER
decode(der, DecodeOptions.RequireDer);                                              // DER alone
decode(der, DecodeOptions.RequireDer | DecodeOptions.NoCopy);                       // several options together
decode(der, { options: DecodeOptions.RequireDer, maxDepth: 16, maxNodes: 10_000 }); // with the limits
decode(der.subarray(2, 5));                                                         // a part: the INTEGER, at offset 0
```

In Go there is one function too, `miniber.Decode(data, options)`, with `0` for no options. The limits are fields of a `miniber.Decoder`, and a part of a slice is a slice of it:

**Go**

```go
der := []byte{0x30, 0x06, 0x02, 0x01, 0x05, 0x01, 0x01, 0xFF} // SEQUENCE { INTEGER 5, BOOLEAN TRUE }

miniber.Decode(der, 0)                                                                   // any BER
miniber.Decode(der, miniber.RequireDER)                                                  // DER alone
miniber.Decode(der, miniber.RequireDER|miniber.NoCopy)                                   // several options together
miniber.Decoder{Options: miniber.RequireDER, MaxDepth: 16, MaxNodes: 10_000}.Decode(der) // with the limits
miniber.Decode(der[2:5], 0)                                                              // a part: the INTEGER, at offset 0
```

In Dart there is one function too, `decode(data)`: the options and the limits are named arguments, and a part of an array is a view of it:

**Dart**

```dart
final der = Uint8List.fromList([0x30, 0x06, 0x02, 0x01, 0x05, 0x01, 0x01, 0xFF]); // SEQUENCE { INTEGER 5, BOOLEAN TRUE }

decode(der);                                                                   // any BER
decode(der, options: DecodeOptions.requireDer);                                // DER alone
decode(der, options: DecodeOptions.requireDer | DecodeOptions.noCopy);         // several options together
decode(der, options: DecodeOptions.requireDer, maxDepth: 16, maxNodes: 10000); // with the limits
decode(Uint8List.sublistView(der, 2, 5));                                      // a part: the INTEGER, at offset 0
```

The data of the first example is BER and not DER (the tag of ELEMENT #2 is written in two octets where one is enough), so `RequireDer` refuses it: these calls have data of their own.

Indefinite lengths, constructed strings and long tag numbers are all decoded. Invalid data throws `Asn1ParseException` (in Go, `Decode` returns a `*miniber.ParseError`: [chapter 8](Untrusted-data-and-errors)).

**Without copying.** The decoder copies the data once, so that the nodes never depend on the array it was given. `DecodeOptions.NoCopy` skips that copy: the nodes then refer to your array, which must not change while they are used.

**C#**

```csharp
byte[] file = File.ReadAllBytes("large.der");
Nodes nodes = Decoder.Decode(file, DecodeOptions.NoCopy);              // no second copy of the file
Nodes part = Decoder.Decode(file, 128, 4096, DecodeOptions.NoCopy);    // a value inside a larger buffer
```

**JavaScript / TypeScript**

```ts
// file: a Uint8Array, such as the Buffer that readFile of node:fs/promises gives
const nodes = decode(file, DecodeOptions.NoCopy);                            // no second copy of the file
const part = decode(file.subarray(128, 128 + 4096), DecodeOptions.NoCopy);   // a value inside a larger buffer
```

**Go**

```go
// file: a []byte, such as os.ReadFile gives
nodes, err := miniber.Decode(file, miniber.NoCopy)              // no second copy of the file
part, err := miniber.Decode(file[128:128+4096], miniber.NoCopy) // a value inside a larger buffer
```

**Dart**

```dart
// file: a Uint8List, such as File('large.der').readAsBytesSync() gives
final nodes = decode(file, options: DecodeOptions.noCopy);                                        // no second copy of the file
final part = decode(Uint8List.sublistView(file, 128, 128 + 4096), options: DecodeOptions.noCopy); // a value inside a larger buffer
```

The option works wherever `DecodeOptions` are taken: `Asn1Schema.Decode`, generated classes, `TryParseSubNodes`. In C#, a `ReadOnlyMemory<byte>` that is not an array (native or pooled memory) is always copied, because the nodes need an array.

**Only what is looked at.** The decoder reads every node of the data. With `DecodeOptions.Lazy` it reads the first level, and the inner nodes of a node are read the first time `Nodes` is asked for: decoding large data costs what is looked at, not all of it.

**C#**

```csharp
Nodes nodes = Decoder.Decode(file, DecodeOptions.Lazy);    // the first level alone
Node entry = nodes[0].Nodes![4];                           // the second level is read here
Nodes fields = entry.Nodes!;                               // and the inner nodes of this one here: the others are not read
```

**JavaScript / TypeScript**

```ts
const nodes = decode(file, DecodeOptions.Lazy);   // the first level alone
const entry = nodes.get(0).nodes.get(4);          // the second level is read here
const fields = entry.nodes;                       // and the inner nodes of this one here: the others are not read
```

**Go**

```go
nodes, err := miniber.Decode(file, miniber.Lazy) // the first level alone
entry := nodes.At(0).Nodes().At(4)               // the second level is read here
fields := entry.Nodes()                          // and the inner nodes of this one here: the others are not read
```

**Dart**

```dart
final nodes = decode(file, options: DecodeOptions.lazy); // the first level alone
final entry = nodes[0].nodes![4];                        // the second level is read here
final fields = entry.nodes!;                             // and the inner nodes of this one here: the others are not read
```

Once read, the nodes are those of decoding without the option, and a node gives the same inner nodes every time, also to several threads. Data that is not valid is found when the part that is not valid is read: the exceptions are the same (`Asn1ParseException`, `UnexpectedEndOfStreamException`), but they come from `Nodes`, and from what reads it (searches, the encoder), instead of from `Decode`. So a part that is never read is never checked, also with `RequireDer` and `RequireCer`, and its nodes are not counted in the maximum number of nodes. The nodes inside an indefinite-length encoding are read with it, to find where it ends; a check that needs the inner nodes of a node (the order of a SET, the segments of a constructed string) reads them. With a schema (`Asn1Schema.Decode`, generated classes) every node that is needed is read at once: there the option has no effect.

In Dart the options are `DecodeOptions.requireDer`, `noCopy`, `lazy` and so on, and the exceptions of inner nodes read late come from `nodes`, as in C#.

In Go `Nodes()` returns no error, so for inner nodes that are not valid it gives `nil`: `node.ReadNodes()` gives the inner nodes together with the error of reading them, and `nodes.ReadAll()` reads all that is left and returns the first error.

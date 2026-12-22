MiniBer for JavaScript and TypeScript is the same library as MiniBer for .NET: one code base in TypeScript, without dependencies, for Node.js and browsers. It is on npm as [`miniber`](https://www.npmjs.com/package/miniber).

```
npm install miniber
```

```ts
import { decode, encode, Node, Tag, Asn1Schema } from "miniber";
```

Everything is exported by the package itself: there are no namespaces to import apart. From 4.4.2 the package has the version number of the NuGet package, and the two are released together.

The guide is one for the libraries of all the languages ([Go](Go) and [Dart](Dart) have a page like this one). Each chapter gives its examples in C# and in JavaScript (which is TypeScript too: the examples have no type annotations, and compile as they are), and says where the two differ. This page says how the names of one become those of the other, so that the chapters need not repeat it.

## Names

Members begin with a small letter, and the rest of the name is the same: `ReadInt32()` is `readInt32()`, `IsConstructed` is `isConstructed`, `Asn1Schema.Parse` is `Asn1Schema.parse`. Classes and enums keep their names (`Node`, `Tag`, `DecodeOptions.RequireDer`). The exceptions to this rule:

| C# | JavaScript / TypeScript |
|----|-------------------------|
| `Decoder.Decode(data)`, `Encoder.Encode(node)` | The functions `decode(data)`, `encode(node)` |
| `Decoder.DefaultMaxDepth`, `Decoder.NoNodeLimit`, `Encoder.MaxDepth` | The constants `defaultMaxDepth`, `noNodeLimit`, `maxEncodingDepth` |
| `Decode(data, options, maxDepth, maxNodes)` | `decode(data, { options, maxDepth, maxNodes })` |
| `Decode(data, offset, count, options)` | `decode(data.subarray(offset, offset + count), options)` |
| `node.Class`, `tag.Class` | `node.tagClass`, `tag.tagClass` |
| `nodes[0]`, `nodes.Count` | `nodes.get(0)`, `nodes.length` |
| `bits[0]` (a `BitString`) | `bits.get(0)` |
| `tag == other` | `tag.equals(other)` |
| `node.TryParseSubNodes(out Nodes? inner)`, which returns `bool` | `node.tryParseSubNodes()`, which returns the nodes or `null` |
| `element["name"]` | `element.field("name")` |
| `element.Int32`, `element.Int64` | `element.number` |
| `schema.Decode(node, type)` | `schema.decodeNode(node, type)` |
| `schema.Encode(element)` | `schema.encodeElement(element)` |
| `schema.Decode(data, type, options, definedBy: table)` | `schema.decode(data, type, { options, definedBy: table })` |
| `object["field"]` (an `Asn1Object`) | `object.get("field")` |
| Named arguments: `recursive: true`, `indented: true`, `checkConstraints: true` | The same arguments by position: `true` |

## Types

| C# | JavaScript / TypeScript |
|----|-------------------------|
| `byte[]`, `ReadOnlyMemory<byte>` | `Uint8Array` |
| `int`, `long`, `double` | `number` (`long` values that are numbers of the data, as `ReadInt64()` gives them: `bigint`) |
| `BigInteger` | `bigint` |
| `DateTimeOffset`, `DateTime` | `Asn1Time`; a `Date` is accepted wherever a time is given ([chapter 5](Reading-values)) |
| `TimeSpan` (a TIME-OF-DAY) | `number`, the seconds since midnight |
| `IDictionary<string, object?>` | An object, or a `Map` |
| `IEnumerable<T>`, `List<T>` | Any iterable; arrays are given back |
| `Asn1Null.Value` | `null` |
| `null` for what is not there | `null`; `undefined` for an index beyond the end of a list |
| `Asn1ParseException`, `UnexpectedEndOfStreamException`, `Asn1SchemaException` | `Asn1ParseError`, `UnexpectedEndOfStreamError`, `Asn1SchemaError` |
| `ArgumentException`, `ArgumentOutOfRangeException` | `RangeError` |
| `InvalidOperationException` | `TypeError` |

The messages of the errors about the data and about the modules are the same, word for word.

## What only one of the two has

| Only in C# | Only in JavaScript and TypeScript |
|------------|-----------------------------------|
| `AsDynamic()` and values built with `dynamic` ([chapters 12](Decoding-with-a-schema) and [13](Encoding-with-a-schema)) | `Asn1Codec`, values as plain objects ([chapter 12](Decoding-with-a-schema)) |
| Classes generated at compile time ([chapter 14](Generated-code)) | TypeScript types written by `miniber generate` ([chapter 14](Generated-code)) |
| `ReadInt32()` and `ReadInt64()` as the two sizes of an integer | `readNumber()`, for an integer a `number` holds exactly |
| `Search(Classes, int)`, the index of a `Nodes` list by identifier octets | `Asn1Time`, as `Date` can't hold what a time of ASN.1 says |
| Native AOT and trimming ([chapter 15](Platforms,-AOT-and-trimming)) | Browsers ([chapter 15](Platforms,-AOT-and-trimming)) |

Everything else is in both, and gives the same results: the two libraries are tested on the same data ([Building and testing](Building-and-testing)).

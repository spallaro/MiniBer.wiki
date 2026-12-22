MiniBer for Dart is the same library as MiniBer for .NET, written in Dart: the nodes, the ASN.1 modules, JSON and XML, and Dart classes generated from the modules. It is in a repository of its own, [miniber-dart](https://github.com/spallaro/miniber-dart), and is the package [miniber](https://pub.dev/packages/miniber) of pub.dev, with no dependencies. It is pure Dart: it runs wherever Dart does, Flutter and the web included.

```
dart pub add miniber
```

```dart
import 'package:miniber/miniber.dart';
```

Everything is in that one library.

The guide is one for the four libraries. Each chapter gives its examples in Dart too, after those in C#, in JavaScript and in Go, and says where Dart differs. This page says how the names of C# become those of Dart, so that the chapters need not repeat it.

## Names

The names are those of C# with a small initial, as Dart writes them: `ReadInt32()` is `readInt32()`, `DecodeOptions.RequireDer` is `DecodeOptions.requireDer`, `Tag.Utf8String` is `Tag.utf8String`. What is not the same:

* **Functions of the library** for decoding and encoding nodes: `Decoder.Decode` is `decode`, `Encoder.Encode` is `encode`.
* **Named arguments** for what C# has as overloads and optional arguments: `decode(data, options: ..., maxDepth: ..., maxNodes: ...)`, `search(tag, recursive: true)`, `schema.encode(type, value, rules: ..., checkConstraints: true)`.
* **Named constructors** for the nodes, which take their inner nodes as a list: `Node.Sequence(a, b)` is `Node.sequence([a, b])`.
* **A name for each form** of what C# overloads by the type of an argument, as Dart has no overloads: `Node.integer(int)` and `Node.bigInteger(BigInt)`, `search`, `searchNumber` and `searchIdentifier`, `toJson` and `elementToJson`.
* **`asn1Null`** for NULL, as `null` is a word of the language: `Node.asn1Null()`, `Tag.asn1Null`, `UniversalTypes.asn1Null`.
* **Getters** for the properties, and **exceptions** where C# throws: both as in C#.

| C# | Dart |
|----|------|
| `Decoder.Decode(data)`, `Decoder.Decode(data, options)` | `decode(data)`, `decode(data, options: options)` |
| `Decoder.Decode(data, options, maxDepth, maxNodes)` | `decode(data, options: options, maxDepth: n, maxNodes: m)` |
| `Decode(data, offset, count, options)` | `decode(Uint8List.sublistView(data, offset, offset + count), options: options)` |
| `Encoder.Encode(node, rules)`, `Encoder.Encode(nodes, rules)` | `node.encode(rules)`, `encode(nodes, rules)` |
| `Decoder.DefaultMaxDepth`, `Decoder.NoNodeLimit`, `Encoder.MaxDepth` | `defaultMaxDepth`, `noNodeLimit`, `maxEncodingDepth` |
| `DecodeOptions.RequireDer \| DecodeOptions.NoCopy` | `DecodeOptions.requireDer \| DecodeOptions.noCopy`; `options.has(flag)`, `options.without(flag)` |
| `new Tag(tagClass, number)`, `Tag.Context(0)`, `Tag.Integer`, `Tag.Null` | `Tag(tagClass, number)`, `Tag.context(0)`, `Tag.integer`, `Tag.asn1Null` |
| `node.Class` | `node.tagClass` |
| `nodes[0]`, `nodes.Count`, `foreach` | `nodes[0]`, `nodes.length`, `for (final node in nodes)`: a `Nodes` is a `List<Node>` that can't be changed |
| `Search(tagNumber)`, `Search(identifierOctets)`, `Search(tag, recursive: true)` | `searchNumber(tagNumber)`, `searchIdentifier(identifierOctets)`, `search(tag, recursive: true)` |
| `First(tag)` | `find(tag)`: `first` is the first node of the list, as in every `List` |
| `SearchPath(4, 0, 0)` | `searchPath([4, 0, 0])` |
| `node.TryParseSubNodes(out Nodes? inner)`, which returns `bool` | `node.tryParseSubNodes()`, which returns the nodes, or `null` |
| `Node.Create(tag, contents)`, `Node.Create(tag, nodes)` | `Node.primitive(tag, contents)`, `Node.constructed(tag, nodes)` |
| `Node.Integer(value)` | `Node.integer(value)` for an `int`, `Node.bigInteger(value)` for a `BigInt` |
| `Node.Null()` | `Node.asn1Null()` |
| `Node.BitString(bytes, unusedBits)` | `Node.bitString(BitString(bytes, unusedBits))` |
| `Node.UtcTime(value)`, `Node.GeneralizedTime(value)` | The same for a `DateTime`; `Node.utcTimeAt(value)`, `Node.generalizedTimeAt(value)` for an `Asn1Time` |
| `ReadInt64()` | `readInt()`, an `int` that is exact everywhere: up to 53 bits |
| `ToString()` | `toString()` |
| `Asn1Schema.Parse(text)`, `Asn1Schema.Parse(texts)` | `Asn1Schema.parse([text])`, `Asn1Schema.parse(texts)` |
| `element["name"]` | `element.field('name')`; `element.get('a.b')` for a path |
| `element.Int32`, `element.Int64`, `element.Integer` | `element.number` (an `int`), `element.integer` (a `BigInt`) |
| `schema.Decode(node, type)` | `schema.decodeNode(node, type)` |
| `schema.Encode(element)` | `schema.encodeElement(element)` |
| `schema.ToJson(element)`, `schema.ToXml(element)` | `schema.elementToJson(element)`, `schema.elementToXml(element)` |
| `new Asn1Choice(alternative, value)` | `Asn1Choice(alternative, value)` |

## Types

| C# | Dart |
|----|------|
| `byte[]`, `ReadOnlyMemory<byte>` | `Uint8List` |
| `int`, `long` | `int` |
| `double` | `double` |
| `BigInteger` | `BigInt` |
| `DateTimeOffset` | `Asn1Time` where a time is read: the instant to the tenth of a microsecond (`unixTicks`, a `BigInt`) and the offset the value was written with (`offsetMinutes`); its `dateTime` is the `DateTime`. Where a time is given, a `DateTime` or an `Asn1Time` |
| `IDictionary<string, object?>` | `Map<String, Object?>` |
| `IEnumerable<T>`, `List<T>` | `Iterable<T>`, `List<T>` |
| `Asn1Null.Value` | `null` |
| `null` for what is not there | `null` |
| `Asn1ParseException` | `Asn1ParseException`, which is a `FormatException` |
| `UnexpectedEndOfStreamException` | `UnexpectedEndOfStreamException` |
| `Asn1SchemaException` | `Asn1SchemaException` |
| `ArgumentException`, `ArgumentOutOfRangeException` | `ArgumentError`, `RangeError` |
| `InvalidOperationException` | `StateError` |

The messages of the errors about the data and about the modules are the same, word for word.

**Numbers.** On the web an `int` is exact only up to 53 bits, so the library gives an `int` only where the value fits there on every platform, and a `BigInt` otherwise: `readInteger()` and `element.integer` give a `BigInt` whatever the size, `readInt()`, `readInt32()` and `element.number` an `int`, and they throw when the value doesn't fit. In the generated classes an INTEGER is an `int` when a range of the module says that its values fit ([chapter 14](Generated-code)).

**Times.** A `DateTime` has no offset, and on the web it stops at the millisecond: an `Asn1Time` keeps both ([chapter 5](Reading-values)).

## What only one has

| Only in the other libraries | Only in Dart |
|-----------------------------|--------------|
| `AsDynamic()` (C#) and the `Asn1Codec` of plain values (JavaScript), values without types written for them ([chapter 12](Decoding-with-a-schema)) | `Asn1Codec<T>`, what the generated classes decode and encode with ([chapter 14](Generated-code)) |
| `ReadInt64()`; `Search(Classes, int)` and the index of a `Nodes` list by identifier octets (C#) | `readInt()`; everything a `List` has, on a `Nodes` list |
| Native AOT and trimming (.NET) ([chapter 15](Platforms,-AOT-and-trimming)) | `DecodeOptions.has` and `without` |

Everything else is in the four, and gives the same results: the libraries are tested on the same data ([Building and testing](Building-and-testing)).

The members of the four libraries, side by side: as they are in C# (`MiniBer` and `MiniBer.Schema` namespaces of the NuGet package), in JavaScript and TypeScript (the npm package `miniber`), in Go (the package `miniber` of the module `github.com/spallaro/miniber-go/v4`) and in Dart (the package `miniber` of pub.dev). The guide explains them; this page lists them.

| Nodes | With a schema | Generated code |
|-------|---------------|----------------|
| [Decoding](#decoding) | [Asn1Schema](#asn1schema) | [C# classes](#generated-c-classes) |
| [Encoding](#encoding) | [Asn1Element](#asn1element) | [Asn1Codec](#asn1codec) |
| [Nodes](#nodes) | [Values to encode](#values-to-encode) | [Codec](#codec) (Go) |
| [Node](#node) | [The model of a schema](#the-model-of-a-schema) | [generateTypeScript](#generatetypescript) |
| [Tag](#tag) | | [GenerateGo](#generatego) |
| [BitString](#bitstring) | | [generateDart](#generatedart) |
| [Asn1Time](#asn1time) | | |
| [Enums](#enums) | | |
| [Errors](#errors) | | |

How the names and the types of one language become those of the others is in [JavaScript and TypeScript](JavaScript-and-TypeScript), in [Go](Go) and in [Dart](Dart). An empty cell means that the member is not in that library. In Go what can fail returns an `error` as its last result, which the tables leave out: `Decode(data, options)` returns `(*Nodes, error)`.

---

## Decoding

[Chapter 2](Decoding), and [chapter 8](Untrusted-data-and-errors) for the limits. In C# the static class `MiniBer.Decoder`; in JavaScript the function `decode`; in Go the function `miniber.Decode`, and the struct `miniber.Decoder` for the limits; in Dart the function `decode`.

| C# | JavaScript / TypeScript | Go | Dart | Description |
|----|-------------------------| --- | --- |-------------|
| `Decoder.Decode(byte[] data)` | `decode(data)` | `Decode(data, 0)` | `decode(data)` | Decodes any BER. Returns `Nodes`. |
| `Decoder.Decode(byte[] data, DecodeOptions options)` | `decode(data, options)` | `Decode(data, options)` | `decode(data, options: options)` | With options. |
| `Decoder.Decode(byte[] data, DecodeOptions options, int maxDepth)` | `decode(data, { options, maxDepth })` | `Decoder{Options: options, MaxDepth: n}.Decode(data)` | `decode(data, options: options, maxDepth: n)` | With a limit on nesting. |
| `Decoder.Decode(byte[] data, DecodeOptions options, int maxDepth, int maxNodes)` | `decode(data, { options, maxDepth, maxNodes })` | `Decoder{Options: options, MaxDepth: n, MaxNodes: m}.Decode(data)` | `decode(data, options: options, maxDepth: n, maxNodes: m)` | Also with a limit on the number of nodes, inner ones included. |
| `Decoder.Decode(byte[] data, int offset, int count, DecodeOptions options[, int maxDepth, int maxNodes])` | `decode(data.subarray(offset, offset + count), ...)` | `Decode(data[offset:offset+count], options)` | `decode(Uint8List.sublistView(data, offset, offset + count), ...)` | A part of an array. |
| `Decoder.Decode(ReadOnlyMemory<byte> data, DecodeOptions options[, int maxDepth, int maxNodes])` | | | | A block of memory (.NET 6 and later). |
| `Decoder.DefaultMaxDepth` | `defaultMaxDepth` | `DefaultMaxDepth` | `defaultMaxDepth` | `64`: the default maximum nesting level. |
| `Decoder.NoNodeLimit` | `noNodeLimit` | `NoNodeLimit` | `noNodeLimit` | `int.MaxValue`: the `maxNodes` of no limit, the default. |

In TypeScript the second argument of `decode` is a `DecodeOptions` or a `DecodeSettings` (`{ options?, maxDepth?, maxNodes? }`), and `data` a `Uint8Array`. In Dart `options`, `maxDepth` and `maxNodes` are named arguments, and `data` is a `Uint8List`.

### DecodeOptions

A flags enum, the same in the four libraries: `DecodeOptions.RequireDer | DecodeOptions.NoCopy`. In Go the values are constants of the package, with the acronyms in capitals, and no options is `0`: `miniber.RequireDER|miniber.NoCopy`, `miniber.RequireCER`. In Dart `DecodeOptions` is a class and the values are its constants, in lowerCamelCase: `DecodeOptions.requireDer | DecodeOptions.noCopy`, `DecodeOptions.none`; `options.has(flag)` tells whether a flag is among them, and `options.without(flag)` takes it away.

| Value | Description |
|-------|-------------|
| `None` | Any BER. |
| `NoData` | The data has tags and lengths only, without contents (e.g. EMV data object lists). [Chapter 7](Data-without-contents). |
| `RequireDer` | Data must be valid DER. [Chapter 6](Strict-DER-and-CER). |
| `RequireCer` | Data must be valid CER. Can't be combined with `RequireDer`. |
| `CheckConstraints` | With a schema: values must satisfy the constraints of their types. [Chapter 12](Decoding-with-a-schema). |
| `NoCopy` | The data is read where it is: the nodes refer to the given array, which must not change while they are used. |
| `Lazy` | The inner nodes of a node are read the first time `Nodes` is asked for: data that is not valid is found then, with the same errors. No effect with a schema. |

---

## Encoding

[Chapter 10](Encoding). In C# the static class `MiniBer.Encoder`; in JavaScript the function `encode`; in Go the function `miniber.Encode` and the methods `Encode` of a node and of a list of nodes; in Dart the function `encode` and the methods `encode` of a node and of a list of nodes. In Go the rules are always given.

| C# | JavaScript / TypeScript | Go | Dart | Description |
|----|-------------------------| --- | --- |-------------|
| `Encoder.Encode(Node node, EncodingRules rules = Der)` | `encode(node, rules?)` | `node.Encode(rules)`, `Encode(rules, node)` | `node.encode([rules])` | Encodes a node. Returns `byte[]` (`Uint8Array`). |
| `Encoder.Encode(IEnumerable<Node> nodes, EncodingRules rules = Der)` | `encode(nodes, rules?)` | `nodes.Encode(rules)`, `Encode(rules, nodes...)` | `nodes.encode([rules])`, `encode(nodes, [rules])` | Encodes nodes one after another (e.g. the result of `Decode`). |
| `Encoder.MaxDepth` | `maxEncodingDepth` | `MaxEncodingDepth` | `maxEncodingDepth` | `1024`: the maximum nesting level of encoded nodes. |

### EncodingRules

| Value | Description |
|-------|-------------|
| `Ber` | Decoded nodes keep their original form; built nodes get minimal definite lengths and primitive strings, as in DER, but SET and SET OF components stay in the given order. |
| `Der` | Distinguished Encoding Rules (the default). |
| `Cer` | Canonical Encoding Rules. |

In Go: `miniber.BER`, `miniber.DER`, `miniber.CER`. In Dart: `EncodingRules.ber`, `EncodingRules.der`, `EncodingRules.cer`.

---

## Nodes

A read-only list of nodes. [Chapter 3](Navigating-nodes). In Go a `*miniber.Nodes`; its methods can be called on `nil`, which is an empty list. In Dart a `Nodes` is an unmodifiable `List<Node>`.

| C# | JavaScript / TypeScript | Go | Dart | Description |
|----|-------------------------| --- | --- |-------------|
| `nodes[int index]` | `get(index)` | `At(index)`: `nil` beyond the end | `nodes[index]`: throws a `RangeError` beyond the end | A node. Beyond the end C# throws, JavaScript gives `undefined`. |
| `Count` | `length` | `Len()` | `length` | How many nodes. |
| `foreach`, LINQ (`IReadOnlyList<Node>`) | `for...of`, `[...nodes]` (`Iterable<Node>`), `toArray()` | `for _, node := range nodes.All()`, `Slice()` | `for (final node in nodes)`, and what a `List<Node>` has | All the nodes. |
| `Nodes.Empty` | `Nodes.empty` | `nil` | `Nodes.empty` | The list without nodes. |
| `Search(int tagNumber, bool recursive = false)` | `search(tagNumber, recursive?)` | `SearchNumber(tagNumber, recursive)` | `searchNumber(tagNumber, recursive: true)` | The nodes with that tag number, whatever the class. |
| `Search(byte[] identifierOctets, bool recursive = false)` | `search(identifierOctets, recursive?)` | `SearchIdentifier(identifierOctets, recursive)` | `searchIdentifier(identifierOctets, recursive: true)`: a `List<int>` | The nodes with those identifier octets (JavaScript: a `Uint8Array` or an array of numbers). |
| `this[params byte[] identifierOctets]` | | | | Same as `Search(byte[])`: `nodes[0xDF, 0x02]`. |
| `Search(Tag tag, bool recursive = false)` | `search(tag, recursive?)` | `Search(tag, recursive)` | `search(tag, recursive: true)` | The nodes with that class and number. |
| `Search(Classes tagClass, int tagNumber, bool recursive = false)` | | | | Same as `Search(new Tag(tagClass, tagNumber), recursive)`. |
| `First(Tag tag, bool recursive = false)` | `first(tag, recursive?)` | `First(tag, recursive)` | `find(tag, recursive: true)` | The first node with that tag, or `null`. |
| `SearchPath(params int[] path)` | `searchPath(...path)` | `SearchPath(path...)` | `searchPath(path)`: a `List<int>` | The node on a path of indexes; `null` if the path is empty or an index doesn't exist. |
| `Descendants()` | `descendants()` | `Descendants()` | `descendants()` | All the nodes and their inner nodes, depth-first in document order. |
| | | `ReadAll()` | | Go, after decoding with `Lazy`: reads every inner node now, and returns the error of the first that is not valid. |
| | | | `Nodes.of(nodes)` | Dart: the list of the given nodes. |

---

## Node

A value of the data, or one built to encode. Read-only. [Chapter 1](Tags,-classes-and-nodes). In Go a `*miniber.Node`, and what the other libraries have as properties are methods. In Dart a `Node`, and they are getters.

### Properties

| C# | JavaScript / TypeScript | Go | Dart | Type | Description |
|----|-------------------------| --- | --- |------|-------------|
| `Tag` | `tag` | `Tag()` | `tag` | `Tag` | Class and tag number. |
| `Class` | `tagClass` | `Class()` | `tagClass` | `Classes` | The class of the tag. |
| `TagNumber` | `tagNumber` | `TagNumber()` | `tagNumber` | `int` / `number` | The tag number. |
| `ContentType` | `contentType` | `ContentType()` | `contentType` | `ContentTypes` | Primitive or constructed. |
| `IsConstructed` | `isConstructed` | `IsConstructed()` | `isConstructed` | `bool` / `boolean` | `true` if `ContentType` is `Constructed`. |
| `Nodes` | `nodes` | `Nodes()`: a `*Nodes`; `ReadNodes()` gives it with the error, after decoding with `Lazy` | `nodes`: a `Nodes?` | `Nodes?` / `Nodes \| null` | The inner nodes; `null` for a primitive node. |
| `Contents` | `contents` | `Contents()`: a `[]byte` | `contents`: a `Uint8List?` | `byte[]?` / `Uint8Array \| null` | The contents octets. |
| `Length` | `length` | `Length()` | `length` | `int` / `number` | The length of the contents. |
| `IndefiniteLength` | `indefiniteLength` | `IndefiniteLength()` | `indefiniteLength` | `bool` / `boolean` | `true` if the length was in the indefinite form (`0x80`). `Length` is then the length of the contents, without the end-of-contents octets. |
| `Offset` | `offset` | `Offset()` | `offset` | `int` / `number` | Where the node starts in the decoded data. |
| `IdentifierOctets` | `identifierOctets` | `IdentifierOctets()` | `identifierOctets`: a `Uint8List?` | `IReadOnlyList<byte>?` / `Uint8Array \| null` | The identifier octets as they were in the data. |
| `LengthOctets` | `lengthOctets` | `LengthOctets()` | `lengthOctets`: a `Uint8List?` | `IReadOnlyList<byte>?` / `Uint8Array \| null` | The length octets as they were in the data. |
| `Node.MaxOidSubidentifierOctets` | `Node.maxOidSubidentifierOctets` | `MaxOIDSubidentifierOctets` | `Node.maxOidSubidentifierOctets` | `64` | The longest OBJECT IDENTIFIER subidentifier the readers accept. |

### Methods

| C# | JavaScript / TypeScript | Go | Dart | Description |
|----|-------------------------| --- | --- |-------------|
| `TryParseSubNodes(out Nodes? nodes)`, returns `bool` | `tryParseSubNodes()`, returns `Nodes \| null` | `TryParseSubNodes(0)`, returns `(*Nodes, bool)` | `tryParseSubNodes()`, returns `Nodes?` | Tries to read `Contents` as nodes; the node is not changed. [Chapter 4](Encodings-inside-OCTET-STRINGs). |
| `TryParseSubNodes(DecodeOptions options, out Nodes? nodes)` | `tryParseSubNodes(options)` | `TryParseSubNodes(options)` | `tryParseSubNodes(options)` | The same, with options. |
| `TryParseSubNodes(DecodeOptions options, int maxDepth, int maxNodes, out Nodes? nodes)` | `tryParseSubNodes(options, maxDepth, maxNodes)` | `Decoder{...}.DecodeContents(node)`, returns `(*Nodes, error)` | `tryParseSubNodes(options, maxDepth, maxNodes)` | The same, with the limits of `Decode` on levels and on the number of nodes. |
| `WithContents(byte[] contents)` | `withContents(contents)` | `WithContents(contents)` | `withContents(contents)` | A primitive node with the same tag and the given contents. |
| `WithNodes(IEnumerable<Node> nodes)`, `WithNodes(params Node[] nodes)` | `withNodes(nodes)`, `withNodes(...nodes)` | `WithNodes(nodes...)` | `withNodes(nodes)`: an `Iterable<Node>` | A constructed node with the same tag and the given inner nodes. |
| `Implicit(Tag tag)` | `implicit(tag)` | `Implicit(tag)` | `implicit(tag)` | A copy with the tag replaced (`[n] IMPLICIT`). |
| `Explicit(Tag tag)` | `explicit(tag)` | `Explicit(tag)` | `explicit(tag)` | A constructed node with the given tag, wrapping this one (`[n] EXPLICIT`). |
| `ToString()` | `toString()` | `String()` | `toString()` | A one-line summary: `0x1A (9F 1A): Class=ContextSpecific, ContentType=Primitive, Length=2`. |
| | | `Err()` | | Go: the error of a node built from a value that is not valid, which `Encode` returns. [Chapter 9](Building-nodes). |

### Factory methods

Static methods that build a node; in Go, functions of the package; in Dart, constructors with a name. [Chapter 9](Building-nodes).

| C# | JavaScript / TypeScript | Go | Dart | ASN.1 type |
|----|-------------------------| --- | --- |------------|
| `Node.Create(Tag tag, byte[] contents)` | `Node.create(tag, contents)` | `NewNode(tag, contents)` | `Node.primitive(tag, contents)` | Any primitive node |
| `Node.Create(Tag tag, params Node[] nodes)`, `Node.Create(Tag tag, IEnumerable<Node> nodes)` | `Node.create(tag, ...nodes)`, `Node.create(tag, nodes)` | `NewConstructed(tag, nodes...)` | `Node.constructed(tag, nodes)` | Any constructed node |
| `Node.Sequence(params Node[] nodes)` | `Node.sequence(...nodes)` | `NewSequence(nodes...)` | `Node.sequence(nodes)` | SEQUENCE, SEQUENCE OF |
| `Node.Set(params Node[] nodes)` | `Node.set(...nodes)` | `NewSet(nodes...)` | `Node.set(nodes)` | SET (DER and CER: sorted by tag) |
| `Node.SetOf(params Node[] nodes)` | `Node.setOf(...nodes)` | `NewSetOf(nodes...)` | `Node.setOf(nodes)` | SET OF (DER and CER: sorted by encoding) |
| `Node.Boolean(bool value)` | `Node.boolean(value)` | `NewBoolean(value)` | `Node.boolean(value)` | BOOLEAN |
| `Node.Integer(long value)`, `Node.Integer(BigInteger value)` | `Node.integer(value)`: a `bigint` or a `number` | `NewInt(value)`: an `int64`; `NewInteger(value)`: a `*big.Int` | `Node.integer(value)`: an `int`; `Node.bigInteger(value)`: a `BigInt` | INTEGER |
| `Node.Enumerated(int value)` | `Node.enumerated(value)` | `NewEnumerated(value)` | `Node.enumerated(value)` | ENUMERATED |
| `Node.Null()` | `Node.null()` | `NewNull()` | `Node.asn1Null()` | NULL |
| `Node.Real(double value)` | `Node.real(value)` | `NewReal(value)` | `Node.real(value)` | REAL |
| `Node.BitString(BitString value)`, `Node.BitString(byte[] bytes, int unusedBits = 0)` | `Node.bitString(value)`, `Node.bitString(bytes, unusedBits?)` | `NewBitString(value)`, `NewBits(octets, unusedBits)` | `Node.bitString(value)`: a `BitString` | BIT STRING |
| `Node.OctetString(byte[] value)` | `Node.octetString(value)` | `NewOctetString(value)` | `Node.octetString(value)` | OCTET STRING |
| `Node.ObjectIdentifier(string value)` | `Node.objectIdentifier(value)` | `NewObjectIdentifier(value)` | `Node.objectIdentifier(value)` | OBJECT IDENTIFIER |
| `Node.RelativeObjectIdentifier(string value)` | `Node.relativeObjectIdentifier(value)` | `NewRelativeOID(value)` | `Node.relativeObjectIdentifier(value)` | RELATIVE-OID |
| `Node.Utf8String(string value)`, `Node.PrintableString(string value)`, `Node.IA5String(string value)` | `Node.utf8String(value)`, `Node.printableString(value)`, `Node.ia5String(value)` | `NewUTF8String(value)`, `NewPrintableString(value)`, `NewIA5String(value)` | `Node.utf8String(value)`, `Node.printableString(value)`, `Node.ia5String(value)` | Character strings |
| `Node.String(UniversalTypes stringType, string value)` | `Node.string(stringType, value)` | `NewString(stringType, value)` | `Node.string(stringType, value)` | Any character string type (checked against its character set) |
| `Node.UtcTime(DateTimeOffset value)` | `Node.utcTime(value)`: a `Date` or an `Asn1Time` | `NewUTCTime(value)`: a `time.Time` | `Node.utcTime(value)`: a `DateTime`; `Node.utcTimeAt(value)`: an `Asn1Time` | UTCTime (years 1950 to 2049) |
| `Node.GeneralizedTime(DateTimeOffset value)` | `Node.generalizedTime(value)`: a `Date` or an `Asn1Time` | `NewGeneralizedTime(value)`: a `time.Time` | `Node.generalizedTime(value)`: a `DateTime`; `Node.generalizedTimeAt(value)`: an `Asn1Time` | GeneralizedTime |

`Sequence`, `Set` and `SetOf` also take a collection of nodes (`IEnumerable<Node>`; JavaScript: any iterable). In Dart they take an `Iterable<Node>`: `Node.sequence([a, b])`.

### Readers

Methods that read the contents as a value. They don't check the tag. [Chapter 5](Reading-values).

| C# | Returns | JavaScript / TypeScript | Returns | Go | Dart | ASN.1 type |
|----|---------|-------------------------|---------| --- | --- |------------|
| `ReadBoolean()` | `bool` | `readBoolean()` | `boolean` | `ReadBoolean()`: `bool` | `readBoolean()`: `bool` | BOOLEAN |
| `ReadInteger()` | `BigInteger` | `readInteger()` | `bigint` | `ReadInteger()`: `*big.Int` | `readInteger()`: `BigInt` | INTEGER |
| `ReadInt32()` | `int` | `readInt32()` | `number` | `ReadInt32()`: `int32` | `readInt32()`: `int` | INTEGER (throws if it doesn't fit) |
| `ReadInt64()` | `long` | `readInt64()` | `bigint` | `ReadInt64()`: `int64` | | INTEGER (throws if it doesn't fit) |
| | | `readNumber()` | `number` | | `readInt()`: `int`, from -(2^53 - 1) to 2^53 - 1 | INTEGER (throws if a `number` doesn't hold it exactly) |
| `ReadEnumerated()` | `int` | `readEnumerated()` | `number` | `ReadEnumerated()`: `int` | `readEnumerated()`: `int` | ENUMERATED |
| `ReadNull()` | | `readNull()` | | `ReadNull()` | `readNull()` | NULL |
| `ReadReal()` | `double` | `readReal()` | `number` | `ReadReal()`: `float64` | `readReal()`: `double` | REAL |
| `ReadBitString()` | `BitString` | `readBitString()` | `BitString` | `ReadBitString()`: `BitString` | `readBitString()`: `BitString` | BIT STRING (primitive or constructed) |
| `ReadOctetString()` | `byte[]` | `readOctetString()` | `Uint8Array` | `ReadOctetString()`: `[]byte` | `readOctetString()`: `Uint8List` | OCTET STRING (primitive or constructed) |
| `ReadObjectIdentifier()` | `string` | `readObjectIdentifier()` | `string` | `ReadObjectIdentifier()`: `string` | `readObjectIdentifier()`: `String` | OBJECT IDENTIFIER, dotted (`1.2.840.113549`) |
| `ReadRelativeObjectIdentifier()` | `string` | `readRelativeObjectIdentifier()` | `string` | `ReadRelativeOID()`: `string` | `readRelativeObjectIdentifier()`: `String` | RELATIVE-OID, dotted |
| `ReadString()` | `string` | `readString()` | `string` | `ReadString()`: `string` | `readString()`: `String` | Character string, by the node's universal tag |
| `ReadString(UniversalTypes stringType)` | `string` | `readString(stringType)` | `string` | `ReadStringAs(stringType)`: `string` | `readString(stringType)`: `String` | Character string of the given type (implicitly tagged strings) |
| `ReadUtcTime()` | `DateTimeOffset` | `readUtcTime()` | `Asn1Time` | `ReadUTCTime()`: `time.Time` | `readUtcTime()`: `Asn1Time` | UTCTime (years 50-99 are 19xx, 00-49 are 20xx) |
| `ReadGeneralizedTime()` | `DateTimeOffset` | `readGeneralizedTime()` | `Asn1Time` | `ReadGeneralizedTime()`: `time.Time` | `readGeneralizedTime()`: `Asn1Time` | GeneralizedTime (no zone: offset 0) |

---

## Tag

A class and a number. A struct in C# and in Go, a class in JavaScript and in Dart.

| C# | JavaScript / TypeScript | Go | Dart | Description |
|----|-------------------------| --- | --- |-------------|
| `new Tag(Classes tagClass, int number)` | `new Tag(tagClass, number)` | `Tag{Class: class, Number: number}` | `Tag(tagClass, number)` | A tag. |
| `Class`, `Number` | `tagClass`, `number` | `Class`, `Number` | `tagClass`, `number` | Class and number. |
| `Tag.Universal(UniversalTypes)`, `Tag.Application(int)`, `Tag.Context(int)`, `Tag.Private(int)` | `Tag.universal(type)`, `Tag.application(number)`, `Tag.context(number)`, `Tag.private(number)` | `UniversalTag(type)`, `ApplicationTag(number)`, `ContextTag(number)`, `PrivateTag(number)` | `Tag.universal(type)`, `Tag.application(number)`, `Tag.context(number)`, `Tag.private(number)` | Tags of each class. |
| `Tag.Boolean`, `Integer`, `BitString`, `OctetString`, `Null`, `ObjectIdentifier`, `Enumerated`, `Utf8String`, `Sequence`, `Set`, `PrintableString`, `IA5String`, `UtcTime`, `GeneralizedTime`, `BmpString` | `Tag.boolean`, `integer`, `bitString`, `octetString`, `null`, `objectIdentifier`, `enumerated`, `utf8String`, `sequence`, `set`, `printableString`, `ia5String`, `utcTime`, `generalizedTime`, `bmpString` | `TagBoolean`, `TagInteger`, `TagBitString`, `TagOctetString`, `TagNull`, `TagObjectIdentifier`, `TagEnumerated`, `TagUTF8String`, `TagSequence`, `TagSet`, `TagPrintableString`, `TagIA5String`, `TagUTCTime`, `TagGeneralizedTime`, `TagBMPString` | `Tag.boolean`, `integer`, `bitString`, `octetString`, `asn1Null`, `objectIdentifier`, `enumerated`, `utf8String`, `sequence`, `set`, `printableString`, `ia5String`, `utcTime`, `generalizedTime`, `bmpString` | Universal tags. |
| `==`, `!=`, `Equals` | `equals(other)` | `==`, `!=` | `==`, `!=` | Same class and number. |
| `ToString()` | `toString()` | `String()` | `toString()` | ASN.1 notation: `[UNIVERSAL 16]`, `[APPLICATION 1]`, `[3]`, `[PRIVATE 2]`. |

---

## BitString

The value of a BIT STRING.

| C# | JavaScript / TypeScript | Go | Dart | Description |
|----|-------------------------| --- | --- |-------------|
| `new BitString(byte[] bytes, int unusedBits)` | `new BitString(bytes, unusedBits?)` | `BitString{Bytes: bytes, UnusedBits: n}`; one that is not valid is refused when it is encoded | `BitString(bytes, [unusedBits])` | Throws `ArgumentOutOfRangeException` (`RangeError`) if `unusedBits` is not 0 to 7, or not 0 for no bytes. |
| `Bytes` | `bytes` | `Bytes` | `bytes` | The bits, packed: the first bit is the most significant bit of the first byte. |
| `UnusedBits` | `unusedBits` | `UnusedBits` | `unusedBits` | Unused bits at the end of the last byte. |
| `Length` | `length` | `Len()` | `length` | Number of bits. |
| `this[int index]` | `get(index)` | `Bit(index)` | `bits[index]` | A bit (0 = first). |
| `ToString()` | `toString()` | `String()` | `toString()` | The bits as `0` and `1`. |

---

## Asn1Time

JavaScript, TypeScript and Dart: the value of a UTCTime or GeneralizedTime, which a `Date` (in Dart a `DateTime`) can't hold whole. In C# a time is a `DateTimeOffset`, in Go a `time.Time` with the offset the value was written with. [Chapter 5](Reading-values).

| JavaScript / TypeScript | Type | Dart | Description |
|--------|------| --- |-------------|
| `new Asn1Time(unixTicks, offsetMinutes?)` | | `Asn1Time(unixTicks, [offsetMinutes])` | A time. |
| `Asn1Time.fromDate(date)` | `Asn1Time` | `Asn1Time.fromDateTime(value)` | The time of a `Date`, with offset 0. |
| `unixTicks` | `bigint` | `unixTicks`: a `BigInt` | The instant: ticks of 100 nanoseconds since 1970-01-01T00:00:00Z. |
| `offsetMinutes` | `number` | `offsetMinutes`: an `int` | The offset from UTC the value was written with. |
| `date` | `Date` | `dateTime`: a `DateTime` in UTC | The instant as a `Date`, to the millisecond. |
| `fractionTicks` | `number` | `fractionTicks`: an `int` | The ticks beyond the whole second. |
| `equals(other)` | `boolean` | `==` | The same instant, whatever the offset. |
| `toString()` | `string` | `toString()` | ISO 8601: `2026-11-30T10:00:00Z`. |
| | | `wholeSeconds`: a `DateTime` | Dart: the instant in UTC, without the fraction of a second. |

---

## Enums

The same in the four libraries. In Go the values are constants of the package: those of `Classes` (the type `Class`) begin with `Class` (`ClassContextSpecific`), those of `UniversalTypes` (the type `UniversalType`) with `Type` (`TypeUTF8String`, `TypeUTCTime`, with the acronyms in capitals), and those of `ContentTypes` (the type `ContentType`) are `Primitive` and `Constructed`. In Dart the values are in lowerCamelCase (`Classes.contextSpecific`, `ContentTypes.primitive`, `UniversalTypes.utf8String`, `UniversalTypes.ia5String`), and `Null` is `UniversalTypes.asn1Null`, as `null` is a word of the language.

| Enum | Values |
|------|--------|
| `Classes` | `Universal`, `Application`, `ContextSpecific`, `Private` |
| `ContentTypes` | `Primitive`, `Constructed` |
| `UniversalTypes` | The universal tag numbers of X.680: `EndOfContents` (0), `Boolean` (1), `Integer` (2), `BitString` (3), `OctetString` (4), `Null` (5), `ObjectIdentifier` (6), `ObjectDescriptor` (7), `External` (8), `Real` (9), `Enumerated` (10), `EmbeddedPdv` (11), `Utf8String` (12), `RelativeOid` (13), `Time` (14), `Sequence` (16), `Set` (17), `NumericString` (18), `PrintableString` (19), `T61String` (20), `VideotexString` (21), `IA5String` (22), `UtcTime` (23), `GeneralizedTime` (24), `GraphicString` (25), `VisibleString` (26), `GeneralString` (27), `UniversalString` (28), `CharacterString` (29), `BmpString` (30), `Date` (31), `TimeOfDay` (32), `DateTime` (33), `Duration` (34), `OidIri` (35), `RelativeOidIri` (36) |
| [`DecodeOptions`](#decodeoptions), [`EncodingRules`](#encodingrules) | Above. |

---

## Errors

[Chapter 8](Untrusted-data-and-errors).

| C# | JavaScript / TypeScript | Go | Dart | Description |
|----|-------------------------| --- | --- |-------------|
| `MiniBer.Asn1ParseException` | `Asn1ParseError` | `*ParseError` | `Asn1ParseException`, which is a `FormatException` | Invalid data. |
| `MiniBer.UnexpectedEndOfStreamException` | `UnexpectedEndOfStreamError` | `ErrUnexpectedEnd`: `errors.Is(err, miniber.ErrUnexpectedEnd)` | `UnexpectedEndOfStreamException` | The data ends too early. Derives from the one above. |
| `MiniBer.Schema.Asn1SchemaException` | `Asn1SchemaError` | `*SchemaError`, with `ModuleName`, `Line`, `Column` | `Asn1SchemaException`, with `moduleName`, `line`, `column` | Invalid ASN.1 module text. `ModuleName`, `Line`, `Column` (`moduleName`, `line`, `column`). |
| `ArgumentException` | `RangeError` | `*ValueError` | `ArgumentError`, `RangeError` | A value the library can't take. |
| `InvalidOperationException` | `TypeError` | `*ValueError` | `StateError` | An `Asn1Element` read as the wrong type. |

---

## Asn1Schema

ASN.1 modules, read and resolved. Chapters [11](ASN.1-modules), [12](Decoding-with-a-schema) and [13](Encoding-with-a-schema). In Go a `*miniber.Schema`.

### Reading modules

| C# | JavaScript / TypeScript | Go | Dart | Description |
|----|-------------------------| --- | --- |-------------|
| `Asn1Schema.Parse(params string[] texts)`, `Parse(IEnumerable<string> texts)` | `Asn1Schema.parse(...texts)`: strings, or arrays of strings | `ParseSchema(texts...)` | `Asn1Schema.parse(texts)`: an `Iterable<String>` | Parses and resolves modules (one or more per text). |
| `Modules` | `modules` | `Modules()` | `modules` | The modules. |
| `Diagnostics` | `diagnostics` | `Diagnostics()` | `diagnostics` | Unsupported constructs, imports from missing modules (`Message`, `ModuleName`, `Line`, `Column`). |
| `GetModule(string name)` | `getModule(name)` | `Module(name)` | `getModule(name)` | A module by name, or `null`. |
| `GetType(string name)`, `TryGetType(...)` | `getType(name)`, `tryGetType(name)` | `Type(name)` | `getType(name)`, `tryGetType(name)` | A type by `Name` or `Module.Name`. |
| `GetValue(string name)`, `TryGetValue(...)` | `getValue(name)`, `tryGetValue(name)` | `Value(name)` | `getValue(name)`, `tryGetValue(name)` | A value by `name` or `Module.name`. |
| `GetClass(string name)`, `TryGetClass(...)` | `getClass(name)`, `tryGetClass(name)` | `Class(name)` | `getClass(name)`, `tryGetClass(name)` | An information object class. |
| `GetObject(string name)`, `TryGetObject(...)` | `getObject(name)`, `tryGetObject(name)` | `Object(name)` | `getObject(name)`, `tryGetObject(name)` | An information object. |
| `GetObjectSet(string name)`, `TryGetObjectSet(...)` | `getObjectSet(name)`, `tryGetObjectSet(name)` | `ObjectSet(name)` | `getObjectSet(name)`, `tryGetObjectSet(name)` | An information object set. |

The `Get` methods throw for a name that is not there. In Dart the `get` methods throw an `ArgumentError`, and the `tryGet` ones return the result or `null`. The `TryGet` ones return `bool` and give the result in an `out` argument in C#, and return the result or `null` in JavaScript. In Go there is one form: `Type`, `Value`, `Class`, `Object` and `ObjectSet` return the result with an `error`, and `Module` gives `nil` for a name that is not there.

### Decoding

Wherever a type is asked, it is its name (`"Order"`, `"Shop.Order"`) or an `Asn1Type`. In Go the methods of `*Schema` take the name, and those of a `SchemaDecoder` or of a `SchemaEncoder`, which have the settings, a `*Type`.

| C# | JavaScript / TypeScript | Go | Dart | Description |
|----|-------------------------| --- | --- |-------------|
| `Decode(byte[] data, type, DecodeOptions options = None, definedBy = null)` | `decode(data, type, options?)` | `Decode(data, typeName, options)` | `decode(data, type, options: options)` | Decodes data as a value of the type. Returns an `Asn1Element`. |
| `Decode(byte[] data, type, DecodeOptions options, int maxDepth, int maxNodes, definedBy = null)` | `decode(data, type, { options, maxDepth, maxNodes, definedBy })` | `SchemaDecoder{Schema: schema, Options: options, MaxDepth: n, MaxNodes: m, DefinedBy: table}.Decode(data, type)` | `decode(data, type, options: options, maxDepth: n, maxNodes: m, definedBy: table)` | With the limits of `Decoder.Decode`, and a table for ANY DEFINED BY. |
| `Decode(byte[] data, int offset, int count, type, ...)` | `decode(data.subarray(...), type, ...)` | `Decode(data[offset:offset+count], typeName, options)` | `decode(Uint8List.sublistView(data, offset, offset + count), type, ...)` | A part of an array. |
| `Decode(Node node, Asn1Type type, definedBy = null)` | `decodeNode(node, type)` | `DecodeNode(node, typeName, 0)` | `decodeNode(node, type)` | Decodes a node already decoded. |
| `Decode(Node node, Asn1Type type, DecodeOptions options, definedBy = null)` | `decodeNode(node, type, options)` | `DecodeNode(node, typeName, options)` | `decodeNode(node, type, options: options)` | The same, with the strict rules that need the schema and the constraints. |
| `FromJson(string json, type, DecodeOptions options = None)` | `fromJson(json, type, options?)` | `FromJSON(json, typeName, options)` | `fromJson(json, type, options: options)` | Reads JSON (JER) as a value of the type. |
| `FromXml(string xml, type, DecodeOptions options = None)` | `fromXml(xml, type, options?)` | `FromXML(xml, typeName, options)` | `fromXml(xml, type, options: options)` | Reads XML (BASIC-XER) as a value of the type. |

`definedBy` is an `IReadOnlyDictionary<string, Asn1Type>` in C#, an object or a `Map` of types by identifier in JavaScript (`DefinedByTable`), a `map[string]*Type` in Go, and a `Map<String, Asn1Type>` in Dart.

### Encoding

| C# | JavaScript / TypeScript | Go | Dart | Description |
|----|-------------------------| --- | --- |-------------|
| `Encode(type, object? value, EncodingRules rules = Der)` | `encode(type, value, rules?)` | `Encode(typeName, value, rules)` | `encode(type, value, rules: rules)` | Encodes a value of the type. Returns `byte[]` (`Uint8Array`). |
| `Encode(type, object? value, EncodingRules rules, bool checkConstraints)` | `encode(type, value, rules, checkConstraints)` | `SchemaEncoder{Schema: schema, Rules: rules, CheckConstraints: true}.Encode(type, value)` | `encode(type, value, rules: rules, checkConstraints: true)` | The same, checking the constraints first if asked. |
| `Encode(Asn1Element element, EncodingRules rules = Der)` | `encodeElement(element, rules?)` | `EncodeElement(element, rules)` | `encodeElement(element, rules: rules)` | Encodes a decoded element again. |
| `ToNode(Asn1Type type, object? value)` | `toNode(type, value)` | `ToNode(typeName, value)` | `toNode(type, value)`: the type can be a name too | Builds the node of a value, to nest or encode later. In JavaScript the type can be a name too. |
| `ToJson(Asn1Element element, bool indented = false)` | `toJson(element, indented?)` | `ToJSON(element, indented)` | `elementToJson(element, indented: true)` | The value as JSON (JER). |
| `ToJson(type, object? value, bool indented = false)` | `toJson(type, value, indented?)` | `ElementOf(typeName, value)`, then `ToJSON` | `toJson(type, value, indented: true)` | The same, from a value given as for `Encode`. |
| `ToXml(Asn1Element element, bool indented = false)` | `toXml(element, indented?)` | `ToXML(element, indented)` | `elementToXml(element, indented: true)` | The value as XML (BASIC-XER). |
| `ToXml(type, object? value, bool indented = false)` | `toXml(type, value, indented?)` | `ElementOf(typeName, value)`, then `ToXML` | `toXml(type, value, indented: true)` | The same, from a value given as for `Encode`. |

---

## Asn1Element

A decoded value, read-only. [Chapter 12](Decoding-with-a-schema). In Go a `*miniber.Element`; its methods can be called on `nil`, which is what a name that is not there gives.

| C# | JavaScript / TypeScript | Go | Dart | Description |
|----|-------------------------| --- | --- |-------------|
| `Name` | `name` | `Name()` | `name` | The component name, or the type name for the outermost element. |
| `Type`, `Definition`, `Kind` | `type`, `definition`, `kind` | `Type()`, `Definition()`, `Kind()` | `type`, `definition`, `kind` | The type at this position, the resolved definition, its kind (`Asn1TypeKind`). |
| `Node` | `node` | `Node()` | `node` | The node the value came from. |
| `IsDefault` | `isDefault` | `IsDefault()` | `isDefault` | `true` for an absent component given with its DEFAULT value. |
| `Value` | `value` | `Value()` | `value` | The value as an object; `null` for NULL and for constructed types. |
| `Boolean` | `boolean` | `Boolean()` | `boolean` | A BOOLEAN. |
| `Integer` | `integer` | `Integer()`: a `*big.Int` | `integer`: a `BigInt` | An INTEGER or ENUMERATED, of any size (`BigInteger`; `bigint`). |
| `Int32`, `Int64` | `number` | `Int64()` | `number`: an `int`, from -(2^53 - 1) to 2^53 - 1; beyond, an `Asn1ParseException` | The same as `int` or `long`; as a `number`. Throws if the value doesn't fit. |
| `Real` | `real` | `Real()` | `real` | A REAL (`double`; `number`). |
| `Text` | `text` | `Text()` | `text` | A character string, or the text of a time. |
| `Bytes` | `bytes` | `Bytes()` | `bytes` | An OCTET STRING (`byte[]`; `Uint8Array`). |
| `Bits` | `bits` | `Bits()` | `bits` | A BIT STRING (`BitString`). |
| `ObjectIdentifier` | `objectIdentifier` | `ObjectIdentifier()` | `objectIdentifier` | An OBJECT IDENTIFIER or RELATIVE-OID, dotted. |
| `Time` | `time` | `Time()`: a `time.Time` | `time`: an `Asn1Time` | A UTCTime, GeneralizedTime, DATE or DATE-TIME (`DateTimeOffset`; `Asn1Time`). |
| `TimeOfDay` | `timeOfDay` | `TimeOfDay()`: a `time.Duration` | `timeOfDay`: the seconds since midnight | A TIME-OF-DAY (`TimeSpan`; the seconds since midnight). |
| `NamedValue` | `namedValue` | `NamedValue()`: `""` if it has none | `namedValue` | The name of an INTEGER or ENUMERATED value, or `null`. |
| `NamedBits` | `namedBits` | `NamedBits()` | `namedBits` | The names of the bits set in a BIT STRING. |
| `Fields` | `fields` | `Fields()` | `fields` | The components of a SEQUENCE or SET. |
| `this[string name]` | `field(name)` | `Field(name)` | `field(name)` | A component by name, or `null`. |
| `Items` | `items` | `Items()` | `items` | The elements of a SEQUENCE OF or SET OF. |
| `Choice`, `Chosen` | `choice`, `chosen` | `Choice()`, `Chosen()` | `choice`, `chosen` | The name of the chosen alternative of a CHOICE, and its element. |
| `DefinedValue` | `definedValue` | `DefinedValue()` | `definedValue` | The value decoded with the type found for it (ANY DEFINED BY, open types, `CONTAINING`). |
| `UnknownExtensions` | `unknownExtensions` | `UnknownExtensions()` | `unknownExtensions` | Components of later versions of the type, as nodes. |
| `Get(string path)` | `get(path)` | `Get(path)` | `get(path)` | An element by path (`"a.b.c"`), or `null`. |
| `AsDynamic()` | | | | The value for the C# `dynamic` keyword: an `Asn1Dynamic` (members by component name, plus `Element` and `Choice`) for SEQUENCE, SET and CHOICE, a list for SEQUENCE OF and SET OF, plain values for the other types. |
| `ToString()` | `toString()` | `String()` | `toString()` | The whole value in a notation close to ASN.1. |

The typed members throw `InvalidOperationException` (`TypeError`) on an element of another type; in Go they return a `*ValueError`, in Dart they throw a `StateError`.

---

## Values to encode

What `Encode` takes for each ASN.1 type is in [chapter 13](Encoding-with-a-schema). These classes are for the values that have no plain form.

| C# | JavaScript / TypeScript | Go | Dart | Description |
|----|-------------------------| --- | --- |-------------|
| `new Asn1Choice(string alternative, object? value)` | `new Asn1Choice(alternative, value)` | `&Choice{Alternative: alternative, Value: value}` | `Asn1Choice(alternative, value)`; a map with one entry does as well: `{'cash': null}` | A CHOICE. In JavaScript an object with one member does as well: `{ cash: null }`. |
| `Asn1Null.Value` | `null` | `nil` | `null` | A NULL. |
| `Asn1Fields` | `Asn1Fields` | | `Asn1Fields`: a `Map<String, Object?>` with `unknownExtensions` | A SEQUENCE or SET with components of later versions: a `Dictionary<string, object?>` (JavaScript: a `Map<string, unknown>`) with `UnknownExtensions`, a list of nodes. |

---

## The model of a schema

What `Asn1Schema` gives to explore the modules: `Asn1Module`, `Asn1Type`, `Asn1Component`, `Asn1NamedNumber`, `Asn1ValueAssignment`, `Asn1Value`, `Asn1Class`, `Asn1ClassField`, `Asn1SyntaxItem`, `Asn1Object`, `Asn1FieldSetting`, `Asn1ObjectSet`, `Asn1Diagnostic`, and the enums `Asn1TypeKind`, `Asn1ValueKind`, `Asn1FieldKind`, `Asn1TagMode`, `Asn1TagDefault`. Their members are in the table of [chapter 11](ASN.1-modules), with what differs in JavaScript. In Go the types have the same names without `Asn1` (`Module`, `Type`, `Component`, `ObjectClass`, `Object`, `ObjectSet`, `Diagnostic`, `TypeKind`...), and their members are fields. In Dart the types have the names of C#, and their members are in lowerCamelCase.

---

## Generated C# classes

C# only. What the source generator writes for the modules of a project: [chapter 14](Generated-code).

| Member | Description |
|--------|-------------|
| `static T Decode(byte[] data, DecodeOptions options = None)` | Decodes a value of the class. |
| `static T Decode(byte[] data, DecodeOptions options, int maxDepth, int maxNodes)` | With the limits. |
| `byte[] Encode(EncodingRules rules = Der)` | Encodes the object. |
| `ToJson`, `static FromJson`, `ToXml`, `static FromXml` | The JSON and XML forms. |
| `Choice` (CHOICE classes) | Which alternative is set: a value of the enum `Alternatives` of the class. |
| `UnknownExtensions`, `UnknownAlternative` (extensible types) | What later versions add. |
| `<Module>Module.Decode<Type>(...)`, `Encode<Type>(...)` | The same for every type, also those without a class. |
| `<Module>Module.<Value>` | The OBJECT IDENTIFIER values as `const string`, the INTEGER values as `const long`. |

---

## Asn1Codec

In JavaScript and TypeScript: the values of a type as plain objects, arrays, strings and numbers. The TypeScript types that `miniber generate` writes are each an `Asn1Codec<T>`. Chapters [12](Decoding-with-a-schema) and [14](Generated-code).

| Member | Returns | Description |
|--------|---------|-------------|
| `new Asn1Codec<T>(schema, type)` | | The codec of a type of a schema. |
| `schema`, `type` | `Asn1Schema`, `Asn1Type` | What it was made with. |
| `decode(data, options?)` | `T` | Decodes data; the second argument as for `Asn1Schema.decode`. |
| `encode(value, rules?, checkConstraints?)` | `Uint8Array` | Encodes a value. |
| `toJson(value, indented?)`, `fromJson(json, options?)` | `string`, `T` | The JSON form (JER). |
| `toXml(value, indented?)`, `fromXml(xml, options?)` | `string`, `T` | The XML form (BASIC-XER). |
| `fromElement(element)` | `T` | The plain value of a decoded `Asn1Element`. |
| `toValue(value)` | | The value as `Asn1Schema.encode` takes it. |

In Dart: the values of a type as Dart values. Each class that `dart run miniber:generate` writes has an `Asn1Codec<T>` as its `codec` (`Order.codec`), and its own `decode`, `encode`, `fromJsonText`, `toJsonText`, `fromXmlText` and `toXmlText`, which call it; a type that is not a class has its codec beside it (`idsCodec`). Dart has no reflection where Flutter and the web run, so a codec is given the two functions that turn an element into the value and the value into what `Asn1Schema.encode` takes: the generated code writes them.

| Member | Returns | Description |
|--------|---------|-------------|
| `Asn1Codec<T>(schema, typeName, fromElement, toValue)` | | The codec of a type of a schema; `schema` is a function that gives the schema when it is first needed. |
| `schema`, `type`, `typeName` | `Asn1Schema`, `Asn1Type`, `String` | What it was made with. |
| `decode(data, options: options, maxDepth: n, maxNodes: m)` | `T` | Decodes data. |
| `decodeNode(node, options: options)` | `T` | Decodes a node already decoded. |
| `encode(value, rules: rules, checkConstraints: true)` | `Uint8List` | Encodes a value, checking the constraints first if asked. |
| `toNode(value)` | `Node` | Builds the node of a value, to nest or encode later. |
| `toJsonText(value, indented: true)`, `fromJsonText(json, options: options)` | `String`, `T` | The JSON form (JER). |
| `toXmlText(value, indented: true)`, `fromXmlText(xml, options: options)` | `String`, `T` | The XML form (BASIC-XER). |
| `fromElement(element)` | `T` | The value of a decoded `Asn1Element`. |
| `toValue(value)` | `Object?` | The value as `Asn1Schema.encode` takes it. |
| `Asn1Codec.present`, `Asn1Codec.nodeOf`, `Asn1Codec.decodedItems`, `Asn1Codec.octetText`, `Asn1Codec.octetsOfText` | | For the generated code. |

---

## Codec

Go only: the values of a type as Go values. The Go types that `miniber generate` writes have each a `Codec[T]`, and a struct written by hand with the same tags has one too. [Chapter 14](Generated-code).

| Member | Returns | Description |
|--------|---------|-------------|
| `NewCodec[T](schema, typeName)` | `*Codec[T]` | The codec of a type of a schema. |
| `NewLazyCodec[T](schema, typeName)` | `*Codec[T]` | The same, with a function that gives the schema when it is first needed: what the generated code uses. |
| `Schema()`, `Type()` | `*Schema`, `*Type` | What it was made with. |
| `Decode(data, options)` | `T` | Decodes data. |
| `Encode(value, rules)` | `[]byte` | Encodes a value. |
| `EncodeChecked(value, rules)` | `[]byte` | The same, checking the constraints first. |
| `ToJSON(value, indented)`, `FromJSON(json, options)` | `string`, `T` | The JSON form (JER). |
| `ToXML(value, indented)`, `FromXML(xml, options)` | `string`, `T` | The XML form (BASIC-XER). |
| `FromElement(element)` | `T` | The value of a decoded `*Element`. |
| `Value(value)` | `any` | The value as `Schema.Encode` takes it. |

---

## generateTypeScript

JavaScript and TypeScript only: what the `miniber generate` command does, in a program. [Chapter 14](Generated-code).

| Member | Description |
|--------|-------------|
| `generateTypeScript(texts, options?)` | Writes the TypeScript of the modules given as text (a string, or an array of them). Throws `Asn1SchemaError` for a module that is not valid. |
| `options.package` | The name the library is imported with. Default: `miniber`. |
| `options.importExtension` | The extension the files import each other with. Default: `.js`. |
| Result: `files` | The files, each with `name` and `text`: one for each module, and `asn1Schema.ts`. |
| Result: `warnings` | What could not be resolved. |

---

## GenerateGo

Go only: what the `miniber generate` command does, in a program. [Chapter 14](Generated-code).

| Member | Description |
|--------|-------------|
| `GenerateGo(texts, options)` | Writes the Go of the modules given as text. Returns a `*SchemaError` for a module that is not valid. |
| `GenerateOptions.Package` | The name of the package. Default: `asn1types`. |
| `GenerateOptions.Import` | The path the library is imported with. Default: `github.com/spallaro/miniber-go/v4`. |
| `GenerateOptions.Int64` | Every INTEGER is an `int64`. |
| Result: `Files` | The files, each with `Name` and `Text`: one for each module, and `schema_asn1.go`. |
| Result: `Warnings` | What could not be resolved. |

---

## generateDart

Dart only: what the `dart run miniber:generate` command does, in a program. [Chapter 14](Generated-code).

| Member | Description |
|--------|-------------|
| `generateDart(texts, options: options)` | Writes the Dart of the modules given as text (an `Iterable<String>`), not formatted. Returns a `GeneratedCode`. Throws `Asn1SchemaException` for a module that is not valid. |
| `GenerateOptions.library` | The name of the file of the library. Default: `schema_asn1.dart`. |
| `GenerateOptions.import` | What the code imports the library from. Default: `package:miniber/miniber.dart`. |
| `GenerateOptions.allInt` | Every INTEGER is an `int`. |
| Result: `files` | The files, each a `GeneratedFile` with `name` and `text`: the library, and a part of it for each module. |
| Result: `warnings` | What the modules have that is not supported, and what was left out. |

The command takes files and folders (a folder stands for its `.asn` files) and `--out <folder>`, which is required; `--library <name>`, `--import <uri>` and `--int` are the three options above, and `--no-format` leaves the files as they are written, not formatted with `dart format`.

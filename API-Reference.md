The members of the two libraries, side by side: on the left as they are in C# (`MiniBer` and `MiniBer.Schema` namespaces of the NuGet package), on the right as they are in JavaScript and TypeScript (the npm package `miniber`). The guide explains them; this page lists them.

| Nodes | With a schema | Generated code |
|-------|---------------|----------------|
| [Decoding](#decoding) | [Asn1Schema](#asn1schema) | [C# classes](#generated-c-classes) |
| [Encoding](#encoding) | [Asn1Element](#asn1element) | [Asn1Codec](#asn1codec) |
| [Nodes](#nodes) | [Values to encode](#values-to-encode) | [generateTypeScript](#generatetypescript) |
| [Node](#node) | [The model of a schema](#the-model-of-a-schema) | |
| [Tag](#tag) | | |
| [BitString](#bitstring) | | |
| [Asn1Time](#asn1time) | | |
| [Enums](#enums) | | |
| [Errors](#errors) | | |

How the names and the types of one language become those of the other is in [JavaScript and TypeScript](JavaScript-and-TypeScript). An empty cell means that the member is not in that library.

---

## Decoding

[Chapter 2](Decoding), and [chapter 8](Untrusted-data-and-errors) for the limits. In C# the static class `MiniBer.Decoder`; in JavaScript the function `decode`.

| C# | JavaScript / TypeScript | Description |
|----|-------------------------|-------------|
| `Decoder.Decode(byte[] data)` | `decode(data)` | Decodes any BER. Returns `Nodes`. |
| `Decoder.Decode(byte[] data, DecodeOptions options)` | `decode(data, options)` | With options. |
| `Decoder.Decode(byte[] data, DecodeOptions options, int maxDepth)` | `decode(data, { options, maxDepth })` | With a limit on nesting. |
| `Decoder.Decode(byte[] data, DecodeOptions options, int maxDepth, int maxNodes)` | `decode(data, { options, maxDepth, maxNodes })` | Also with a limit on the number of nodes, inner ones included. |
| `Decoder.Decode(byte[] data, int offset, int count, DecodeOptions options[, int maxDepth, int maxNodes])` | `decode(data.subarray(offset, offset + count), ...)` | A part of an array. |
| `Decoder.Decode(ReadOnlyMemory<byte> data, DecodeOptions options[, int maxDepth, int maxNodes])` | | A block of memory (.NET 6 and later). |
| `Decoder.DefaultMaxDepth` | `defaultMaxDepth` | `64`: the default maximum nesting level. |
| `Decoder.NoNodeLimit` | `noNodeLimit` | `int.MaxValue`: the `maxNodes` of no limit, the default. |

In TypeScript the second argument of `decode` is a `DecodeOptions` or a `DecodeSettings` (`{ options?, maxDepth?, maxNodes? }`), and `data` a `Uint8Array`.

### DecodeOptions

A flags enum, the same in the two libraries: `DecodeOptions.RequireDer | DecodeOptions.NoCopy`.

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

[Chapter 10](Encoding). In C# the static class `MiniBer.Encoder`; in JavaScript the function `encode`.

| C# | JavaScript / TypeScript | Description |
|----|-------------------------|-------------|
| `Encoder.Encode(Node node, EncodingRules rules = Der)` | `encode(node, rules?)` | Encodes a node. Returns `byte[]` (`Uint8Array`). |
| `Encoder.Encode(IEnumerable<Node> nodes, EncodingRules rules = Der)` | `encode(nodes, rules?)` | Encodes nodes one after another (e.g. the result of `Decode`). |
| `Encoder.MaxDepth` | `maxEncodingDepth` | `1024`: the maximum nesting level of encoded nodes. |

### EncodingRules

| Value | Description |
|-------|-------------|
| `Ber` | Decoded nodes keep their original form; built nodes get minimal definite lengths and primitive strings, as in DER, but SET and SET OF components stay in the given order. |
| `Der` | Distinguished Encoding Rules (the default). |
| `Cer` | Canonical Encoding Rules. |

---

## Nodes

A read-only list of nodes. [Chapter 3](Navigating-nodes).

| C# | JavaScript / TypeScript | Description |
|----|-------------------------|-------------|
| `nodes[int index]` | `get(index)` | A node. Beyond the end C# throws, JavaScript gives `undefined`. |
| `Count` | `length` | How many nodes. |
| `foreach`, LINQ (`IReadOnlyList<Node>`) | `for...of`, `[...nodes]` (`Iterable<Node>`), `toArray()` | All the nodes. |
| `Nodes.Empty` | `Nodes.empty` | The list without nodes. |
| `Search(int tagNumber, bool recursive = false)` | `search(tagNumber, recursive?)` | The nodes with that tag number, whatever the class. |
| `Search(byte[] identifierOctets, bool recursive = false)` | `search(identifierOctets, recursive?)` | The nodes with those identifier octets (JavaScript: a `Uint8Array` or an array of numbers). |
| `this[params byte[] identifierOctets]` | | Same as `Search(byte[])`: `nodes[0xDF, 0x02]`. |
| `Search(Tag tag, bool recursive = false)` | `search(tag, recursive?)` | The nodes with that class and number. |
| `Search(Classes tagClass, int tagNumber, bool recursive = false)` | | Same as `Search(new Tag(tagClass, tagNumber), recursive)`. |
| `First(Tag tag, bool recursive = false)` | `first(tag, recursive?)` | The first node with that tag, or `null`. |
| `SearchPath(params int[] path)` | `searchPath(...path)` | The node on a path of indexes; `null` if the path is empty or an index doesn't exist. |
| `Descendants()` | `descendants()` | All the nodes and their inner nodes, depth-first in document order. |

---

## Node

A value of the data, or one built to encode. Read-only. [Chapter 1](Tags,-classes-and-nodes).

### Properties

| C# | JavaScript / TypeScript | Type | Description |
|----|-------------------------|------|-------------|
| `Tag` | `tag` | `Tag` | Class and tag number. |
| `Class` | `tagClass` | `Classes` | The class of the tag. |
| `TagNumber` | `tagNumber` | `int` / `number` | The tag number. |
| `ContentType` | `contentType` | `ContentTypes` | Primitive or constructed. |
| `IsConstructed` | `isConstructed` | `bool` / `boolean` | `true` if `ContentType` is `Constructed`. |
| `Nodes` | `nodes` | `Nodes?` / `Nodes \| null` | The inner nodes; `null` for a primitive node. |
| `Contents` | `contents` | `byte[]?` / `Uint8Array \| null` | The contents octets. |
| `Length` | `length` | `int` / `number` | The length of the contents. |
| `IndefiniteLength` | `indefiniteLength` | `bool` / `boolean` | `true` if the length was in the indefinite form (`0x80`). `Length` is then the length of the contents, without the end-of-contents octets. |
| `Offset` | `offset` | `int` / `number` | Where the node starts in the decoded data. |
| `IdentifierOctets` | `identifierOctets` | `IReadOnlyList<byte>?` / `Uint8Array \| null` | The identifier octets as they were in the data. |
| `LengthOctets` | `lengthOctets` | `IReadOnlyList<byte>?` / `Uint8Array \| null` | The length octets as they were in the data. |
| `Node.MaxOidSubidentifierOctets` | `Node.maxOidSubidentifierOctets` | `64` | The longest OBJECT IDENTIFIER subidentifier the readers accept. |

### Methods

| C# | JavaScript / TypeScript | Description |
|----|-------------------------|-------------|
| `TryParseSubNodes(out Nodes? nodes)`, returns `bool` | `tryParseSubNodes()`, returns `Nodes \| null` | Tries to read `Contents` as nodes; the node is not changed. [Chapter 4](Encodings-inside-OCTET-STRINGs). |
| `TryParseSubNodes(DecodeOptions options, out Nodes? nodes)` | `tryParseSubNodes(options)` | The same, with options. |
| `WithContents(byte[] contents)` | `withContents(contents)` | A primitive node with the same tag and the given contents. |
| `WithNodes(IEnumerable<Node> nodes)`, `WithNodes(params Node[] nodes)` | `withNodes(nodes)`, `withNodes(...nodes)` | A constructed node with the same tag and the given inner nodes. |
| `Implicit(Tag tag)` | `implicit(tag)` | A copy with the tag replaced (`[n] IMPLICIT`). |
| `Explicit(Tag tag)` | `explicit(tag)` | A constructed node with the given tag, wrapping this one (`[n] EXPLICIT`). |
| `ToString()` | `toString()` | A one-line summary: `0x1A (9F 1A): Class=ContextSpecific, ContentType=Primitive, Length=2`. |

### Factory methods

Static methods that build a node. [Chapter 9](Building-nodes).

| C# | JavaScript / TypeScript | ASN.1 type |
|----|-------------------------|------------|
| `Node.Create(Tag tag, byte[] contents)` | `Node.create(tag, contents)` | Any primitive node |
| `Node.Create(Tag tag, params Node[] nodes)`, `Node.Create(Tag tag, IEnumerable<Node> nodes)` | `Node.create(tag, ...nodes)`, `Node.create(tag, nodes)` | Any constructed node |
| `Node.Sequence(params Node[] nodes)` | `Node.sequence(...nodes)` | SEQUENCE, SEQUENCE OF |
| `Node.Set(params Node[] nodes)` | `Node.set(...nodes)` | SET (DER and CER: sorted by tag) |
| `Node.SetOf(params Node[] nodes)` | `Node.setOf(...nodes)` | SET OF (DER and CER: sorted by encoding) |
| `Node.Boolean(bool value)` | `Node.boolean(value)` | BOOLEAN |
| `Node.Integer(long value)`, `Node.Integer(BigInteger value)` | `Node.integer(value)`: a `bigint` or a `number` | INTEGER |
| `Node.Enumerated(int value)` | `Node.enumerated(value)` | ENUMERATED |
| `Node.Null()` | `Node.null()` | NULL |
| `Node.Real(double value)` | `Node.real(value)` | REAL |
| `Node.BitString(BitString value)`, `Node.BitString(byte[] bytes, int unusedBits = 0)` | `Node.bitString(value)`, `Node.bitString(bytes, unusedBits?)` | BIT STRING |
| `Node.OctetString(byte[] value)` | `Node.octetString(value)` | OCTET STRING |
| `Node.ObjectIdentifier(string value)` | `Node.objectIdentifier(value)` | OBJECT IDENTIFIER |
| `Node.RelativeObjectIdentifier(string value)` | `Node.relativeObjectIdentifier(value)` | RELATIVE-OID |
| `Node.Utf8String(string value)`, `Node.PrintableString(string value)`, `Node.IA5String(string value)` | `Node.utf8String(value)`, `Node.printableString(value)`, `Node.ia5String(value)` | Character strings |
| `Node.String(UniversalTypes stringType, string value)` | `Node.string(stringType, value)` | Any character string type (checked against its character set) |
| `Node.UtcTime(DateTimeOffset value)` | `Node.utcTime(value)`: a `Date` or an `Asn1Time` | UTCTime (years 1950 to 2049) |
| `Node.GeneralizedTime(DateTimeOffset value)` | `Node.generalizedTime(value)`: a `Date` or an `Asn1Time` | GeneralizedTime |

`Sequence`, `Set` and `SetOf` also take a collection of nodes (`IEnumerable<Node>`; JavaScript: any iterable).

### Readers

Methods that read the contents as a value. They don't check the tag. [Chapter 5](Reading-values).

| C# | Returns | JavaScript / TypeScript | Returns | ASN.1 type |
|----|---------|-------------------------|---------|------------|
| `ReadBoolean()` | `bool` | `readBoolean()` | `boolean` | BOOLEAN |
| `ReadInteger()` | `BigInteger` | `readInteger()` | `bigint` | INTEGER |
| `ReadInt32()` | `int` | `readInt32()` | `number` | INTEGER (throws if it doesn't fit) |
| `ReadInt64()` | `long` | `readInt64()` | `bigint` | INTEGER (throws if it doesn't fit) |
| | | `readNumber()` | `number` | INTEGER (throws if a `number` doesn't hold it exactly) |
| `ReadEnumerated()` | `int` | `readEnumerated()` | `number` | ENUMERATED |
| `ReadNull()` | | `readNull()` | | NULL |
| `ReadReal()` | `double` | `readReal()` | `number` | REAL |
| `ReadBitString()` | `BitString` | `readBitString()` | `BitString` | BIT STRING (primitive or constructed) |
| `ReadOctetString()` | `byte[]` | `readOctetString()` | `Uint8Array` | OCTET STRING (primitive or constructed) |
| `ReadObjectIdentifier()` | `string` | `readObjectIdentifier()` | `string` | OBJECT IDENTIFIER, dotted (`1.2.840.113549`) |
| `ReadRelativeObjectIdentifier()` | `string` | `readRelativeObjectIdentifier()` | `string` | RELATIVE-OID, dotted |
| `ReadString()` | `string` | `readString()` | `string` | Character string, by the node's universal tag |
| `ReadString(UniversalTypes stringType)` | `string` | `readString(stringType)` | `string` | Character string of the given type (implicitly tagged strings) |
| `ReadUtcTime()` | `DateTimeOffset` | `readUtcTime()` | `Asn1Time` | UTCTime (years 50-99 are 19xx, 00-49 are 20xx) |
| `ReadGeneralizedTime()` | `DateTimeOffset` | `readGeneralizedTime()` | `Asn1Time` | GeneralizedTime (no zone: offset 0) |

---

## Tag

A class and a number. A struct in C#, a class in JavaScript.

| C# | JavaScript / TypeScript | Description |
|----|-------------------------|-------------|
| `new Tag(Classes tagClass, int number)` | `new Tag(tagClass, number)` | A tag. |
| `Class`, `Number` | `tagClass`, `number` | Class and number. |
| `Tag.Universal(UniversalTypes)`, `Tag.Application(int)`, `Tag.Context(int)`, `Tag.Private(int)` | `Tag.universal(type)`, `Tag.application(number)`, `Tag.context(number)`, `Tag.private(number)` | Tags of each class. |
| `Tag.Boolean`, `Integer`, `BitString`, `OctetString`, `Null`, `ObjectIdentifier`, `Enumerated`, `Utf8String`, `Sequence`, `Set`, `PrintableString`, `IA5String`, `UtcTime`, `GeneralizedTime`, `BmpString` | `Tag.boolean`, `integer`, `bitString`, `octetString`, `null`, `objectIdentifier`, `enumerated`, `utf8String`, `sequence`, `set`, `printableString`, `ia5String`, `utcTime`, `generalizedTime`, `bmpString` | Universal tags. |
| `==`, `!=`, `Equals` | `equals(other)` | Same class and number. |
| `ToString()` | `toString()` | ASN.1 notation: `[UNIVERSAL 16]`, `[APPLICATION 1]`, `[3]`, `[PRIVATE 2]`. |

---

## BitString

The value of a BIT STRING.

| C# | JavaScript / TypeScript | Description |
|----|-------------------------|-------------|
| `new BitString(byte[] bytes, int unusedBits)` | `new BitString(bytes, unusedBits?)` | Throws `ArgumentOutOfRangeException` (`RangeError`) if `unusedBits` is not 0 to 7, or not 0 for no bytes. |
| `Bytes` | `bytes` | The bits, packed: the first bit is the most significant bit of the first byte. |
| `UnusedBits` | `unusedBits` | Unused bits at the end of the last byte. |
| `Length` | `length` | Number of bits. |
| `this[int index]` | `get(index)` | A bit (0 = first). |
| `ToString()` | `toString()` | The bits as `0` and `1`. |

---

## Asn1Time

JavaScript and TypeScript only: the value of a UTCTime or GeneralizedTime, which a `Date` can't hold whole. In C# a time is a `DateTimeOffset`. [Chapter 5](Reading-values).

| Member | Type | Description |
|--------|------|-------------|
| `new Asn1Time(unixTicks, offsetMinutes?)` | | A time. |
| `Asn1Time.fromDate(date)` | `Asn1Time` | The time of a `Date`, with offset 0. |
| `unixTicks` | `bigint` | The instant: ticks of 100 nanoseconds since 1970-01-01T00:00:00Z. |
| `offsetMinutes` | `number` | The offset from UTC the value was written with. |
| `date` | `Date` | The instant as a `Date`, to the millisecond. |
| `fractionTicks` | `number` | The ticks beyond the whole second. |
| `equals(other)` | `boolean` | The same instant, whatever the offset. |
| `toString()` | `string` | ISO 8601: `2026-11-30T10:00:00Z`. |

---

## Enums

The same in the two libraries.

| Enum | Values |
|------|--------|
| `Classes` | `Universal`, `Application`, `ContextSpecific`, `Private` |
| `ContentTypes` | `Primitive`, `Constructed` |
| `UniversalTypes` | The universal tag numbers of X.680: `EndOfContents` (0), `Boolean` (1), `Integer` (2), `BitString` (3), `OctetString` (4), `Null` (5), `ObjectIdentifier` (6), `ObjectDescriptor` (7), `External` (8), `Real` (9), `Enumerated` (10), `EmbeddedPdv` (11), `Utf8String` (12), `RelativeOid` (13), `Time` (14), `Sequence` (16), `Set` (17), `NumericString` (18), `PrintableString` (19), `T61String` (20), `VideotexString` (21), `IA5String` (22), `UtcTime` (23), `GeneralizedTime` (24), `GraphicString` (25), `VisibleString` (26), `GeneralString` (27), `UniversalString` (28), `CharacterString` (29), `BmpString` (30), `Date` (31), `TimeOfDay` (32), `DateTime` (33), `Duration` (34), `OidIri` (35), `RelativeOidIri` (36) |
| [`DecodeOptions`](#decodeoptions), [`EncodingRules`](#encodingrules) | Above. |

---

## Errors

[Chapter 8](Untrusted-data-and-errors).

| C# | JavaScript / TypeScript | Description |
|----|-------------------------|-------------|
| `MiniBer.Asn1ParseException` | `Asn1ParseError` | Invalid data. |
| `MiniBer.UnexpectedEndOfStreamException` | `UnexpectedEndOfStreamError` | The data ends too early. Derives from the one above. |
| `MiniBer.Schema.Asn1SchemaException` | `Asn1SchemaError` | Invalid ASN.1 module text. `ModuleName`, `Line`, `Column` (`moduleName`, `line`, `column`). |
| `ArgumentException` | `RangeError` | A value the library can't take. |
| `InvalidOperationException` | `TypeError` | An `Asn1Element` read as the wrong type. |

---

## Asn1Schema

ASN.1 modules, read and resolved. Chapters [11](ASN.1-modules), [12](Decoding-with-a-schema) and [13](Encoding-with-a-schema).

### Reading modules

| C# | JavaScript / TypeScript | Description |
|----|-------------------------|-------------|
| `Asn1Schema.Parse(params string[] texts)`, `Parse(IEnumerable<string> texts)` | `Asn1Schema.parse(...texts)`: strings, or arrays of strings | Parses and resolves modules (one or more per text). |
| `Modules` | `modules` | The modules. |
| `Diagnostics` | `diagnostics` | Unsupported constructs, imports from missing modules (`Message`, `ModuleName`, `Line`, `Column`). |
| `GetModule(string name)` | `getModule(name)` | A module by name, or `null`. |
| `GetType(string name)`, `TryGetType(...)` | `getType(name)`, `tryGetType(name)` | A type by `Name` or `Module.Name`. |
| `GetValue(string name)`, `TryGetValue(...)` | `getValue(name)`, `tryGetValue(name)` | A value by `name` or `Module.name`. |
| `GetClass(string name)`, `TryGetClass(...)` | `getClass(name)`, `tryGetClass(name)` | An information object class. |
| `GetObject(string name)`, `TryGetObject(...)` | `getObject(name)`, `tryGetObject(name)` | An information object. |
| `GetObjectSet(string name)`, `TryGetObjectSet(...)` | `getObjectSet(name)`, `tryGetObjectSet(name)` | An information object set. |

The `Get` methods throw for a name that is not there. The `TryGet` ones return `bool` and give the result in an `out` argument in C#, and return the result or `null` in JavaScript.

### Decoding

Wherever a type is asked, it is its name (`"Order"`, `"Shop.Order"`) or an `Asn1Type`.

| C# | JavaScript / TypeScript | Description |
|----|-------------------------|-------------|
| `Decode(byte[] data, type, DecodeOptions options = None, definedBy = null)` | `decode(data, type, options?)` | Decodes data as a value of the type. Returns an `Asn1Element`. |
| `Decode(byte[] data, type, DecodeOptions options, int maxDepth, int maxNodes, definedBy = null)` | `decode(data, type, { options, maxDepth, maxNodes, definedBy })` | With the limits of `Decoder.Decode`, and a table for ANY DEFINED BY. |
| `Decode(byte[] data, int offset, int count, type, ...)` | `decode(data.subarray(...), type, ...)` | A part of an array. |
| `Decode(Node node, Asn1Type type, definedBy = null)` | `decodeNode(node, type)` | Decodes a node already decoded. |
| `Decode(Node node, Asn1Type type, DecodeOptions options, definedBy = null)` | `decodeNode(node, type, options)` | The same, with the strict rules that need the schema and the constraints. |
| `FromJson(string json, type, DecodeOptions options = None)` | `fromJson(json, type, options?)` | Reads JSON (JER) as a value of the type. |
| `FromXml(string xml, type, DecodeOptions options = None)` | `fromXml(xml, type, options?)` | Reads XML (BASIC-XER) as a value of the type. |

`definedBy` is an `IReadOnlyDictionary<string, Asn1Type>` in C#, and an object or a `Map` of types by identifier in JavaScript (`DefinedByTable`).

### Encoding

| C# | JavaScript / TypeScript | Description |
|----|-------------------------|-------------|
| `Encode(type, object? value, EncodingRules rules = Der)` | `encode(type, value, rules?)` | Encodes a value of the type. Returns `byte[]` (`Uint8Array`). |
| `Encode(type, object? value, EncodingRules rules, bool checkConstraints)` | `encode(type, value, rules, checkConstraints)` | The same, checking the constraints first if asked. |
| `Encode(Asn1Element element, EncodingRules rules = Der)` | `encodeElement(element, rules?)` | Encodes a decoded element again. |
| `ToNode(Asn1Type type, object? value)` | `toNode(type, value)` | Builds the node of a value, to nest or encode later. In JavaScript the type can be a name too. |
| `ToJson(Asn1Element element, bool indented = false)` | `toJson(element, indented?)` | The value as JSON (JER). |
| `ToJson(type, object? value, bool indented = false)` | `toJson(type, value, indented?)` | The same, from a value given as for `Encode`. |
| `ToXml(Asn1Element element, bool indented = false)` | `toXml(element, indented?)` | The value as XML (BASIC-XER). |
| `ToXml(type, object? value, bool indented = false)` | `toXml(type, value, indented?)` | The same, from a value given as for `Encode`. |

---

## Asn1Element

A decoded value, read-only. [Chapter 12](Decoding-with-a-schema).

| C# | JavaScript / TypeScript | Description |
|----|-------------------------|-------------|
| `Name` | `name` | The component name, or the type name for the outermost element. |
| `Type`, `Definition`, `Kind` | `type`, `definition`, `kind` | The type at this position, the resolved definition, its kind (`Asn1TypeKind`). |
| `Node` | `node` | The node the value came from. |
| `IsDefault` | `isDefault` | `true` for an absent component given with its DEFAULT value. |
| `Value` | `value` | The value as an object; `null` for NULL and for constructed types. |
| `Boolean` | `boolean` | A BOOLEAN. |
| `Integer` | `integer` | An INTEGER or ENUMERATED, of any size (`BigInteger`; `bigint`). |
| `Int32`, `Int64` | `number` | The same as `int` or `long`; as a `number`. Throws if the value doesn't fit. |
| `Real` | `real` | A REAL (`double`; `number`). |
| `Text` | `text` | A character string, or the text of a time. |
| `Bytes` | `bytes` | An OCTET STRING (`byte[]`; `Uint8Array`). |
| `Bits` | `bits` | A BIT STRING (`BitString`). |
| `ObjectIdentifier` | `objectIdentifier` | An OBJECT IDENTIFIER or RELATIVE-OID, dotted. |
| `Time` | `time` | A UTCTime, GeneralizedTime, DATE or DATE-TIME (`DateTimeOffset`; `Asn1Time`). |
| `TimeOfDay` | `timeOfDay` | A TIME-OF-DAY (`TimeSpan`; the seconds since midnight). |
| `NamedValue` | `namedValue` | The name of an INTEGER or ENUMERATED value, or `null`. |
| `NamedBits` | `namedBits` | The names of the bits set in a BIT STRING. |
| `Fields` | `fields` | The components of a SEQUENCE or SET. |
| `this[string name]` | `field(name)` | A component by name, or `null`. |
| `Items` | `items` | The elements of a SEQUENCE OF or SET OF. |
| `Choice`, `Chosen` | `choice`, `chosen` | The name of the chosen alternative of a CHOICE, and its element. |
| `DefinedValue` | `definedValue` | The value decoded with the type found for it (ANY DEFINED BY, open types, `CONTAINING`). |
| `UnknownExtensions` | `unknownExtensions` | Components of later versions of the type, as nodes. |
| `Get(string path)` | `get(path)` | An element by path (`"a.b.c"`), or `null`. |
| `AsDynamic()` | | The value for the C# `dynamic` keyword: an `Asn1Dynamic` (members by component name, plus `Element` and `Choice`) for SEQUENCE, SET and CHOICE, a list for SEQUENCE OF and SET OF, plain values for the other types. |
| `ToString()` | `toString()` | The whole value in a notation close to ASN.1. |

The typed members throw `InvalidOperationException` (`TypeError`) on an element of another type.

---

## Values to encode

What `Encode` takes for each ASN.1 type is in [chapter 13](Encoding-with-a-schema). These classes are for the values that have no plain form.

| C# | JavaScript / TypeScript | Description |
|----|-------------------------|-------------|
| `new Asn1Choice(string alternative, object? value)` | `new Asn1Choice(alternative, value)` | A CHOICE. In JavaScript an object with one member does as well: `{ cash: null }`. |
| `Asn1Null.Value` | `null` | A NULL. |
| `Asn1Fields` | `Asn1Fields` | A SEQUENCE or SET with components of later versions: a `Dictionary<string, object?>` (JavaScript: a `Map<string, unknown>`) with `UnknownExtensions`, a list of nodes. |

---

## The model of a schema

What `Asn1Schema` gives to explore the modules: `Asn1Module`, `Asn1Type`, `Asn1Component`, `Asn1NamedNumber`, `Asn1ValueAssignment`, `Asn1Value`, `Asn1Class`, `Asn1ClassField`, `Asn1SyntaxItem`, `Asn1Object`, `Asn1FieldSetting`, `Asn1ObjectSet`, `Asn1Diagnostic`, and the enums `Asn1TypeKind`, `Asn1ValueKind`, `Asn1FieldKind`, `Asn1TagMode`, `Asn1TagDefault`. Their members are in the table of [chapter 11](ASN.1-modules), with what differs in JavaScript.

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

JavaScript and TypeScript only: the values of a type as plain objects, arrays, strings and numbers. The TypeScript types that `miniber generate` writes are each an `Asn1Codec<T>`. Chapters [12](Decoding-with-a-schema) and [14](Generated-code).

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

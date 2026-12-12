## Object MiniBer.Decoder
| Method | Return type | Description |
|--------|-------------|-------------|
| `Decode(byte[] data, DecodeOptions decodeOptions, int maxDepth, int maxNodes)` | `Nodes` | Decodes `data`, limiting nesting to `maxDepth` levels and the nodes, inner ones included, to `maxNodes`. |
| `Decode(byte[] data, DecodeOptions decodeOptions, int maxDepth)` | `Nodes` | Same as `Decode(data, decodeOptions, maxDepth, NoNodeLimit)`. |
| `Decode(byte[] data, int offset, int count, DecodeOptions decodeOptions[, int maxDepth, int maxNodes])` | `Nodes` | Decodes a part of an array. |
| `Decode(ReadOnlyMemory<byte> data, DecodeOptions decodeOptions[, int maxDepth, int maxNodes])` | `Nodes` | Decodes a block of memory (.NET 6 and later). |
| `Decode(byte[] data, DecodeOptions decodeOptions)` | `Nodes` | Same as `Decode(data, decodeOptions, DefaultMaxDepth)`. |
| `Decode(byte[] data)`                              | `Nodes` | Same as `Decode(data, DecodeOptions.None)`. |

| Field | Value | Description |
|-------|-------|-------------|
| `DefaultMaxDepth` | `64` | Default maximum nesting level. |
| `NoNodeLimit` | `int.MaxValue` | The `maxNodes` of no limit: the default. |

## Enum MiniBer.DecodeOptions
| Value | Description |
|-------|-------------|
| `None`       | Any BER. |
| `NoData`     | The data has tags and lengths only, without contents (e.g. EMV data object lists). |
| `RequireDer` | Data must be valid DER. |
| `RequireCer` | Data must be valid CER. Can't be combined with `RequireDer`. |
| `CheckConstraints` | With a schema: values must satisfy the constraints of their types. |
| `NoCopy` | The data is read where it is: the nodes refer to the given array, which must not change while they are used. |
| `Lazy` | The inner nodes of a node are read the first time `Nodes` is asked for: data that is not valid is found then, with the same exceptions. No effect with a schema. |

## Object MiniBer.Encoder
| Method | Return type | Description |
|--------|-------------|-------------|
| `Encode(Node node, EncodingRules rules = Der)` | `byte[]` | Encodes a node. |
| `Encode(IEnumerable<Node> nodes, EncodingRules rules = Der)` | `byte[]` | Encodes nodes one after another (e.g. the result of `Decode`). |

| Field | Value | Description |
|-------|-------|-------------|
| `MaxDepth` | `1024` | Maximum nesting level of encoded nodes. |

## Enum MiniBer.EncodingRules
| Value | Description |
|-------|-------------|
| `Ber` | Decoded nodes keep their original form; built nodes get minimal definite lengths and primitive strings, as in DER, but SET and SET OF components stay in the given order. |
| `Der` | Distinguished Encoding Rules (the default). |
| `Cer` | Canonical Encoding Rules. |

## Object MiniBer.Nodes
A read-only list of nodes (`IReadOnlyList<Node>`: index, `Count`, `foreach`), with `Nodes.Empty` and:

| Method | Return type | Description |
|--------|-------------|-------------|
| `Search(int tagNumber)`                 | `Nodes` | Search all nodes based on `TagNumber` property. |
| `Search(byte[] identifierOctects)`      | `Nodes` | Search all nodes, based on `IdentifierOctets` property. |
| `this[params byte[] identifierOctects]` | `Nodes` | Same as `Search(byte[] identifierOctects)`. |
| `SearchPath(params int[] path)`         | `Node?` | Searches a node on a path of indexes. Returns `null` if the path is empty or an index doesn't exist. |
| `Search(int tagNumber, bool recursive)` | `Nodes` | Same as `Search(int)`, also on inner nodes if `recursive`. |
| `Search(byte[] identifierOctects, bool recursive)` | `Nodes` | Same as `Search(byte[])`, also on inner nodes if `recursive`. |
| `Search(Tag tag, bool recursive = false)` | `Nodes` | Search all nodes with the given class and number. |
| `Search(Classes tagClass, int tagNumber, bool recursive = false)` | `Nodes` | Same as `Search(new Tag(tagClass, tagNumber), recursive)`. |
| `First(Tag tag, bool recursive = false)` | `Node?` | First node with the given tag, or `null`. |
| `Descendants()`                         | `IEnumerable<Node>` | All the nodes and their inner nodes, depth-first in document order. |

## Object MiniBer.Node
| Property | Type | Description |
|----------|------|-------------|
| `TagNumber`          | `int`          | The elaborated tag number. |
| `Tag`                | `Tag`          | Class and tag number. |
| `IsConstructed`      | `bool`         | `true` if `ContentType` is `Constructed`. |
| `Offset`             | `int`          | Offset of the node on the decoded data. |
| `IdentifierOctets`   | `IReadOnlyList<byte>?` | The original identifier octets. |
| `Class`              | `Classes`      | Class of the node. |
| `ContentType`        | `ContentTypes` | Content type of the node. |
| `Nodes`              | `Nodes?`       | Inner nodes of the node. |
| `Length`             | `int`          | The calculated length of the contents. |
| `IndefiniteLength`   | `bool`         | `true` if the length was encoded in the indefinite form (`0x80`). `Length` is then the length of the contents, without the end-of-contents octets. |
| `LengthOctets`       | `IReadOnlyList<byte>?` | The original length octets. |
| `Contents`           | `byte[]?`      | Data contents. |

| Field | Value | Description |
|-------|-------|-------------|
| `MaxOidSubidentifierOctets` | `64` | Longest OBJECT IDENTIFIER subidentifier the readers accept. |

| Method | Return type | Description |
|--------|-------------|-------------|
| `TryParseSubNodes(DecodeOptions decodeOptions, out Nodes? nodes)` | `bool` | Tries to read `Contents` as nodes; the node is not changed. |
| `TryParseSubNodes(out Nodes? nodes)` | `bool` | Same, with `DecodeOptions.None`. |
| `WithContents(byte[] contents)` | `Node` | A primitive node with the same tag and the given contents. |
| `WithNodes(IEnumerable<Node> nodes)`, `WithNodes(params Node[] nodes)` | `Node` | A constructed node with the same tag and the given inner nodes. |
| `Implicit(Tag tag)` | `Node` | A copy with the tag replaced (`[n] IMPLICIT`). |
| `Explicit(Tag tag)` | `Node` | A constructed node with the given tag, wrapping this one (`[n] EXPLICIT`). |

All the properties are read-only: nodes are made by the decoder and by the factory methods below.

| Factory method | ASN.1 type |
|----------------|------------|
| `Node.Create(Tag tag, byte[] contents)` | Any primitive node |
| `Node.Create(Tag tag, params Node[] nodes)`, `Node.Create(Tag tag, IEnumerable<Node> nodes)` | Any constructed node |
| `Node.Sequence(params Node[] nodes)` | SEQUENCE, SEQUENCE OF |
| `Node.Set(params Node[] nodes)` | SET (DER/CER: sorted by tag) |
| `Node.SetOf(params Node[] nodes)` | SET OF (DER/CER: sorted by encoding) |
| `Node.Boolean(bool value)` | BOOLEAN |
| `Node.Integer(long value)`, `Node.Integer(BigInteger value)` | INTEGER |
| `Node.Enumerated(int value)` | ENUMERATED |
| `Node.Null()` | NULL |
| `Node.Real(double value)` | REAL |
| `Node.BitString(BitString value)`, `Node.BitString(byte[] bytes, int unusedBits = 0)` | BIT STRING |
| `Node.OctetString(byte[] value)` | OCTET STRING |
| `Node.ObjectIdentifier(string value)` | OBJECT IDENTIFIER |
| `Node.RelativeObjectIdentifier(string value)` | RELATIVE-OID |
| `Node.Utf8String(string value)`, `Node.PrintableString(string value)`, `Node.IA5String(string value)` | Character strings |
| `Node.String(UniversalTypes stringType, string value)` | Any character string type (checked against its character set) |
| `Node.UtcTime(DateTimeOffset value)` | UTCTime (years 1950 to 2049) |
| `Node.GeneralizedTime(DateTimeOffset value)` | GeneralizedTime |

`Sequence`, `Set` and `SetOf` also take an `IEnumerable<Node>`.

| Reader | Return type | ASN.1 type |
|--------|-------------|------------|
| `ReadBoolean()` | `bool` | BOOLEAN |
| `ReadInteger()` | `BigInteger` | INTEGER |
| `ReadInt32()`, `ReadInt64()` | `int`, `long` | INTEGER (throws if it doesn't fit) |
| `ReadEnumerated()` | `int` | ENUMERATED |
| `ReadNull()` | | NULL |
| `ReadReal()` | `double` | REAL |
| `ReadBitString()` | `BitString` | BIT STRING (primitive or constructed) |
| `ReadOctetString()` | `byte[]` | OCTET STRING (primitive or constructed) |
| `ReadObjectIdentifier()` | `string` | OBJECT IDENTIFIER, dotted (`1.2.840.113549`) |
| `ReadRelativeObjectIdentifier()` | `string` | RELATIVE-OID, dotted |
| `ReadString()` | `string` | Character string, by the node's universal tag |
| `ReadString(UniversalTypes stringType)` | `string` | Character string of the given type (implicitly tagged strings) |
| `ReadUtcTime()` | `DateTimeOffset` | UTCTime (years 50-99 are 19xx, 00-49 are 20xx) |
| `ReadGeneralizedTime()` | `DateTimeOffset` | GeneralizedTime (no zone: offset 0) |

## Struct MiniBer.Tag
| Member | Description |
|--------|-------------|
| `Tag(Classes tagClass, int number)` | A tag. |
| `Class`, `Number` | Class and number. |
| `Universal(UniversalTypes)`, `Application(int)`, `Context(int)`, `Private(int)` | Tags of each class. |
| `Boolean`, `Integer`, `BitString`, `OctetString`, `Null`, `ObjectIdentifier`, `Enumerated`, `Utf8String`, `Sequence`, `Set`, `PrintableString`, `IA5String`, `UtcTime`, `GeneralizedTime`, `BmpString` | Universal tags. |
| `==`, `!=`, `Equals` | Same class and number. |
| `ToString()` | ASN.1 notation: `[UNIVERSAL 16]`, `[APPLICATION 1]`, `[3]`, `[PRIVATE 2]`. |

## Object MiniBer.BitString
| Member | Type | Description |
|--------|------|-------------|
| `BitString(byte[] bytes, int unusedBits)` | | Throws `ArgumentOutOfRangeException` if `unusedBits` is not 0 to 7, or not 0 for empty `bytes`. |
| `Bytes` | `byte[]` | The bits, packed: the first bit is the most significant bit of `Bytes[0]`. |
| `UnusedBits` | `int` | Unused bits at the end of the last byte. |
| `Length` | `int` | Number of bits. |
| `this[int index]` | `bool` | A bit (0 = first). |
| `ToString()` | `string` | The bits as `0` and `1`. |

## Exceptions
| Exception | Description |
|-----------|-------------|
| `MiniBer.Asn1ParseException` | Invalid data. |
| `MiniBer.UnexpectedEndOfStreamException` | The data ends too early. Derives from `Asn1ParseException`. |
| `MiniBer.Schema.Asn1SchemaException` | Invalid ASN.1 module text. `ModuleName`, `Line`, `Column`. |

## Object MiniBer.Schema.Asn1Schema
| Member | Type | Description |
|--------|------|-------------|
| `Parse(params string[] texts)`, `Parse(IEnumerable<string> texts)` | `Asn1Schema` | Parses and resolves modules (one or more per text). |
| `Modules` | `IReadOnlyList<Asn1Module>` | The modules, with `Types`, `Values`, `Imports`, `TagDefault`, `ObjectIdentifier`. |
| `Diagnostics` | `IReadOnlyList<Asn1Diagnostic>` | Unsupported constructs, imports from missing modules (`Message`, `ModuleName`, `Line`, `Column`). |
| `GetType(string name)`, `TryGetType(...)` | `Asn1Type` | A type by `Name` or `Module.Name`. |
| `GetValue(string name)`, `TryGetValue(...)` | `Asn1ValueAssignment` | A value by `name` or `Module.name`. |
| `GetClass(string name)`, `TryGetClass(...)` | `Asn1Class` | An information object class by `NAME` or `Module.NAME`. |
| `GetObject(string name)`, `TryGetObject(...)` | `Asn1Object` | An information object by `name` or `Module.name`. |
| `GetObjectSet(string name)`, `TryGetObjectSet(...)` | `Asn1ObjectSet` | An information object set by `Name` or `Module.Name`. |
| `GetModule(string name)` | `Asn1Module?` | A module by name. |
| `Decode(byte[] data, string typeName, DecodeOptions options = None, definedBy = null)` | `Asn1Element` | Decodes data as a value of the type. |
| `Decode(byte[] data, Asn1Type type, DecodeOptions options = None, definedBy = null)` | `Asn1Element` | Same, with the type. |
| `Decode(byte[] data, string typeName or Asn1Type type, DecodeOptions options, int maxDepth, int maxNodes, definedBy = null)` | `Asn1Element` | Same, with the limits of `Decoder.Decode`. |
| `Decode(byte[] data, int offset, int count, string typeName, DecodeOptions options = None, definedBy = null)` | `Asn1Element` | A part of an array; with an `Asn1Type` and the limits too. |
| `Decode(Node node, Asn1Type type, definedBy = null)` | `Asn1Element` | Decodes an already decoded node. |
| `Decode(Node node, Asn1Type type, DecodeOptions options, definedBy = null)` | `Asn1Element` | Same, with the strict rules that need the schema and the constraints. |
| `Encode(string typeName, object? value, EncodingRules rules = Der)` | `byte[]` | Encodes a value of the type. |
| `Encode(Asn1Type type, object? value, EncodingRules rules = Der)` | `byte[]` | Same, with the type. |
| `Encode(string typeName or Asn1Type type, object? value, EncodingRules rules, bool checkConstraints)` | `byte[]` | Same, checking the constraints first if asked. |
| `Encode(Asn1Element element, EncodingRules rules = Der)` | `byte[]` | Encodes a decoded element again. |
| `ToNode(Asn1Type type, object? value)` | `Node` | Builds the node of a value, to nest or encode later. |
| `ToJson(Asn1Element element, bool indented = false)` | `string` | The value as JSON (JER). |
| `ToJson(string typeName or Asn1Type type, object? value, bool indented = false)` | `string` | Same, from a value given as for `Encode`. |
| `FromJson(string json, string typeName or Asn1Type type, DecodeOptions options = None)` | `Asn1Element` | Reads JSON (JER) as a value of the type. |
| `ToXml(Asn1Element element, bool indented = false)`, `ToXml(typeName or type, value, indented)` | `string` | The value as XML (BASIC-XER). |
| `FromXml(string xml, string typeName or Asn1Type type, DecodeOptions options = None)` | `Asn1Element` | Reads XML (BASIC-XER) as a value of the type. |

`definedBy` is an `IReadOnlyDictionary<string, Asn1Type>`.

`Asn1Element` has `Name`, `Type`, `Definition`, `Kind`, `Node`, `IsDefault`, `Value`; `Boolean`, `Integer`, `Int32`, `Int64`, `Real`, `Text`, `TimeOfDay`, `Bytes`, `Bits`, `NamedBits`, `NamedValue`, `ObjectIdentifier`, `Time`; `Fields` and `this[name]` (SEQUENCE, SET), `Items` (SEQUENCE OF, SET OF), `Choice` and `Chosen` (CHOICE), `DefinedValue` (ANY DEFINED BY), `UnknownExtensions`, and `Get("a.b.c")` for paths.

`Asn1Element.AsDynamic()` gives the value for the C# `dynamic` keyword: an `Asn1Dynamic` (members by component name, plus `Element` and `Choice`) for SEQUENCE, SET and CHOICE, a list for SEQUENCE OF and SET OF, plain values for the other types ([chapter 12](Decoding-with-a-schema)).

`Asn1Type` has `Kind`, `UniversalType`, `Tag` and `TagMode`, `Components` (with `Name`, `Type`, `IsOptional`, `DefaultValue`, `IsExtensionAddition`), `IsExtensible`, `ElementType`, `NamedNumbers`, `DefinedBy`, `Constraint`, and for references `ReferenceName`, `Target` and `Resolve()`.

Values for `Encode`: `Asn1Choice(string alternative, object? value)` for a CHOICE, `Asn1Null.Value` for NULL, `Asn1Fields` (a `Dictionary<string, object?>` with `UnknownExtensions`) for a SEQUENCE or SET with components of later versions.

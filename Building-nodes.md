*Names are written as in C#. In JavaScript, TypeScript and Dart they are the same with a small initial; in Go they are those of the package `miniber`, and what can fail returns an `error`. What differs is said where it does: see [JavaScript and TypeScript](JavaScript-and-TypeScript), [Go](Go) and [Dart](Dart).*

Factory methods on `Node` (in Go, functions of the package: `miniber.NewSequence`, `miniber.NewInt`; in Dart, named constructors, which take their nodes as a list: `Node.sequence([...])`) build nodes with canonical (DER) contents:

**C#**

```csharp
// AlgorithmIdentifier { rsaEncryption, NULL }, plus an implicitly tagged integer.
Node node = Node.Sequence(
    Node.Sequence(
        Node.ObjectIdentifier("1.2.840.113549.1.1.1"),
        Node.Null()),
    Node.Integer(5).Implicit(Tag.Context(0)));
```

**JavaScript / TypeScript**

```ts
// AlgorithmIdentifier { rsaEncryption, NULL }, plus an implicitly tagged integer.
const node = Node.sequence(
    Node.sequence(
        Node.objectIdentifier("1.2.840.113549.1.1.1"),
        Node.null()),
    Node.integer(5).implicit(Tag.context(0)));
```

**Go**

```go
// AlgorithmIdentifier { rsaEncryption, NULL }, plus an implicitly tagged integer.
node := miniber.NewSequence(
    miniber.NewSequence(
        miniber.NewObjectIdentifier("1.2.840.113549.1.1.1"),
        miniber.NewNull()),
    miniber.NewInt(5).Implicit(miniber.ContextTag(0)))
```

**Dart**

```dart
// AlgorithmIdentifier { rsaEncryption, NULL }, plus an implicitly tagged integer.
final node = Node.sequence([
  Node.sequence([
    Node.objectIdentifier('1.2.840.113549.1.1.1'),
    Node.asn1Null(),
  ]),
  Node.integer(5).implicit(Tag.context(0)),
]);
```

| C# | JavaScript / TypeScript | Go | Dart | ASN.1 type |
|----|-------------------------| --- | --- |------------|
| `Node.Boolean(bool)` | `Node.boolean(boolean)` | `miniber.NewBoolean(bool)` | `Node.boolean(bool)` | BOOLEAN |
| `Node.Integer(long)`, `Node.Integer(BigInteger)` | `Node.integer(bigint \| number)` | `miniber.NewInt(int64)`, `miniber.NewInteger(*big.Int)` | `Node.integer(int)`, `Node.bigInteger(BigInt)` | INTEGER (`-129` is `02 02 FF 7F`) |
| `Node.Enumerated(int)` | `Node.enumerated(number)` | `miniber.NewEnumerated(int)` | `Node.enumerated(int)` | ENUMERATED |
| `Node.Null()` | `Node.null()` | `miniber.NewNull()` | `Node.asn1Null()` | NULL |
| `Node.Real(double)` | `Node.real(number)` | `miniber.NewReal(float64)` | `Node.real(double)` | REAL, in the form DER and CER require: base 2 (`1.5` is `09 03 80 FF 03`), special octets for infinities, NaN and minus zero |
| `Node.BitString(BitString)`, `Node.BitString(byte[] bytes, int unusedBits = 0)` | `Node.bitString(BitString)`, `Node.bitString(Uint8Array, unusedBits?)` | `miniber.NewBitString(BitString)`, `miniber.NewBits([]byte, unusedBits)` | `Node.bitString(BitString)` | BIT STRING |
| `Node.OctetString(byte[])` | `Node.octetString(Uint8Array)` | `miniber.NewOctetString([]byte)` | `Node.octetString(Uint8List)` | OCTET STRING |
| `Node.ObjectIdentifier(string)`, `Node.RelativeObjectIdentifier(string)` | `Node.objectIdentifier(string)`, `Node.relativeObjectIdentifier(string)` | `miniber.NewObjectIdentifier(string)`, `miniber.NewRelativeOID(string)` | `Node.objectIdentifier(String)`, `Node.relativeObjectIdentifier(String)` | OBJECT IDENTIFIER, RELATIVE-OID |
| `Node.Utf8String`, `Node.PrintableString`, `Node.IA5String` | `Node.utf8String`, `Node.printableString`, `Node.ia5String` | `miniber.NewUTF8String`, `miniber.NewPrintableString`, `miniber.NewIA5String` | `Node.utf8String`, `Node.printableString`, `Node.ia5String` | Character strings (an error for a character the type can't hold, an unpaired surrogate included) |
| `Node.String(UniversalTypes type, string)` | `Node.string(UniversalTypes, string)` | `miniber.NewString(UniversalType, string)` | `Node.string(UniversalTypes, String)` | Any character string type, checked against its character set |
| `Node.UtcTime(DateTimeOffset)`, `Node.GeneralizedTime(DateTimeOffset)` | `Node.utcTime(Date \| Asn1Time)`, `Node.generalizedTime(Date \| Asn1Time)` | `miniber.NewUTCTime(time.Time)`, `miniber.NewGeneralizedTime(time.Time)` | `Node.utcTime(DateTime)`, `Node.generalizedTime(DateTime)`; `Node.utcTimeAt(Asn1Time)`, `Node.generalizedTimeAt(Asn1Time)` | Times, written in UTC (`Z`); UTCTime only for years 1950 to 2049 |
| `Node.Sequence(...)`, `Node.Set(...)`, `Node.SetOf(...)` | `Node.sequence(...)`, `Node.set(...)`, `Node.setOf(...)` | `miniber.NewSequence(...)`, `miniber.NewSet(...)`, `miniber.NewSetOf(...)` | `Node.sequence([...])`, `Node.set([...])`, `Node.setOf([...])` | SEQUENCE (also SEQUENCE OF), SET, SET OF |
| `Node.Create(Tag, byte[] contents)` | `Node.create(Tag, Uint8Array)` | `miniber.NewNode(Tag, []byte)` | `Node.primitive(Tag, Uint8List)` | Any primitive value |
| `Node.Create(Tag, params Node[] nodes)` | `Node.create(Tag, ...nodes)` | `miniber.NewConstructed(Tag, ...*Node)` | `Node.constructed(Tag, [...])` | Any constructed value |

A value a factory can't take (a character its string type doesn't allow, a year UTCTime can't write) throws `ArgumentException` in C#, `RangeError` in JavaScript and `ArgumentError` in Dart. In Go the functions always return a node, so that they can be written one inside the other: a node that could not be built holds the error, a `*miniber.ValueError`, which `node.Err()` tells and `Encode` returns.

The constructed factories take the nodes as arguments, or a collection of them (`IEnumerable<Node>`; JavaScript: any iterable).

Tags:

**C#**

```csharp
Node.Integer(5).Implicit(Tag.Context(0)); // [0] IMPLICIT INTEGER: 80 01 05
Node.Integer(5).Explicit(Tag.Context(1)); // [1] EXPLICIT INTEGER: A1 03 02 01 05
Node.Create(Tag.Application(5), [0x01, 0x02]);            // 45 02 01 02
Node.Create(Tag.Private(3), Node.Null(), Node.Boolean(false)); // E3 05 05 00 01 01 00
```

**JavaScript / TypeScript**

```ts
Node.integer(5).implicit(Tag.context(0)); // [0] IMPLICIT INTEGER: 80 01 05
Node.integer(5).explicit(Tag.context(1)); // [1] EXPLICIT INTEGER: A1 03 02 01 05
Node.create(Tag.application(5), Uint8Array.of(0x01, 0x02));    // 45 02 01 02
Node.create(Tag.private(3), Node.null(), Node.boolean(false)); // E3 05 05 00 01 01 00
```

**Go**

```go
miniber.NewInt(5).Implicit(miniber.ContextTag(0))                                            // [0] IMPLICIT INTEGER: 80 01 05
miniber.NewInt(5).Explicit(miniber.ContextTag(1))                                            // [1] EXPLICIT INTEGER: A1 03 02 01 05
miniber.NewNode(miniber.ApplicationTag(5), []byte{0x01, 0x02})                               // 45 02 01 02
miniber.NewConstructed(miniber.PrivateTag(3), miniber.NewNull(), miniber.NewBoolean(false)) // E3 05 05 00 01 01 00
```

**Dart**

```dart
Node.integer(5).implicit(Tag.context(0))                                 // [0] IMPLICIT INTEGER: 80 01 05
Node.integer(5).explicit(Tag.context(1))                                 // [1] EXPLICIT INTEGER: A1 03 02 01 05
Node.primitive(Tag.application(5), Uint8List.fromList([0x01, 0x02]))     // 45 02 01 02
Node.constructed(Tag.private(3), [Node.asn1Null(), Node.boolean(false)]) // E3 05 05 00 01 01 00
```

`Implicit` returns a copy with the tag replaced; `Explicit` wraps the node in a constructed one. `Node.Create(tag, contents)` copies the contents.

**Changing a tree.** Nodes don't change, so a change is a new node. `WithContents(bytes)` gives a primitive node with the same tag and other contents; `WithNodes(nodes)` a constructed node with the same tag and other inner nodes, with the length and the contents that follow from them. The node they are called on stays as it was.

**C#**

```csharp
Node tree = Decoder.Decode(data)[0];                       // SEQUENCE { [0] { 5 }, SET { 7 } }
Node set = tree.Nodes![1];

Node changed = tree.WithNodes(
    tree.Nodes[0],                                         // kept: nodes can be shared between trees
    set.WithNodes(set.Nodes![0].WithContents([0x09]), Node.Integer(300)));

byte[] der = Encoder.Encode(changed);                      // 30 0E A0 03 02 01 05 31 07 02 01 09 02 02 01 2C
```

**JavaScript / TypeScript**

```ts
const tree = decode(data).get(0);                          // SEQUENCE { [0] { 5 }, SET { 7 } }
const set = tree.nodes.get(1);

const changed = tree.withNodes(
    tree.nodes.get(0),                                     // kept: nodes can be shared between trees
    set.withNodes(set.nodes.get(0).withContents(Uint8Array.of(0x09)), Node.integer(300)));

const der = encode(changed);                               // 30 0E A0 03 02 01 05 31 07 02 01 09 02 02 01 2C
```

**Go**

```go
nodes, err := miniber.Decode(data, 0)
tree := nodes.At(0) // SEQUENCE { [0] { 5 }, SET { 7 } }
set := tree.Nodes().At(1)

changed := tree.WithNodes(
    tree.Nodes().At(0), // kept: nodes can be shared between trees
    set.WithNodes(set.Nodes().At(0).WithContents([]byte{0x09}), miniber.NewInt(300)))

der, err := changed.Encode(miniber.DER) // 30 0E A0 03 02 01 05 31 07 02 01 09 02 02 01 2C
```

**Dart**

```dart
final tree = decode(data)[0]; // SEQUENCE { [0] { 5 }, SET { 7 } }
final set = tree.nodes![1];

final changed = tree.withNodes([
  tree.nodes![0], // kept: nodes can be shared between trees
  set.withNodes([set.nodes![0].withContents(Uint8List.fromList([0x09])), Node.integer(300)]),
]);

final der = changed.encode(); // 30 0E A0 03 02 01 05 31 07 02 01 09 02 02 01 2C
```

`Set` and `SetOf` differ only in the order DER and CER give them: SET components by tag, SET OF components by encoding.

**C#**

```csharp
Node.SetOf(Node.Integer(300), Node.Integer(2)); // DER: 31 07 02 01 02 02 02 01 2C
Node.Set(Node.Utf8String("a"), Node.Boolean(true)); // DER: 31 06 01 01 FF 0C 01 61
```

**JavaScript / TypeScript**

```ts
Node.setOf(Node.integer(300), Node.integer(2));     // DER: 31 07 02 01 02 02 02 01 2C
Node.set(Node.utf8String("a"), Node.boolean(true)); // DER: 31 06 01 01 FF 0C 01 61
```

**Go**

```go
miniber.NewSetOf(miniber.NewInt(300), miniber.NewInt(2))            // DER: 31 07 02 01 02 02 02 01 2C
miniber.NewSet(miniber.NewUTF8String("a"), miniber.NewBoolean(true)) // DER: 31 06 01 01 FF 0C 01 61
```

**Dart**

```dart
Node.setOf([Node.integer(300), Node.integer(2)])     // DER: 31 07 02 01 02 02 02 01 2C
Node.set([Node.utf8String('a'), Node.boolean(true)]) // DER: 31 06 01 01 FF 0C 01 61
```

Factory methods on `Node` build nodes with canonical (DER) contents:

```csharp
// AlgorithmIdentifier { rsaEncryption, NULL }, plus an implicitly tagged integer.
Node node = Node.Sequence(
    Node.Sequence(
        Node.ObjectIdentifier("1.2.840.113549.1.1.1"),
        Node.Null()),
    Node.Integer(5).Implicit(Tag.Context(0)));
```

| Factory method | ASN.1 type |
|----------------|------------|
| `Node.Boolean(bool)` | BOOLEAN |
| `Node.Integer(long)`, `Node.Integer(BigInteger)` | INTEGER (`-129` is `02 02 FF 7F`) |
| `Node.Enumerated(int)` | ENUMERATED |
| `Node.Null()` | NULL |
| `Node.Real(double)` | REAL, in the form DER and CER require: base 2 (`1.5` is `09 03 80 FF 03`), special octets for infinities, NaN and minus zero |
| `Node.BitString(BitString)`, `Node.BitString(byte[] bytes, int unusedBits = 0)` | BIT STRING |
| `Node.OctetString(byte[])` | OCTET STRING |
| `Node.ObjectIdentifier(string)`, `Node.RelativeObjectIdentifier(string)` | OBJECT IDENTIFIER, RELATIVE-OID |
| `Node.Utf8String`, `Node.PrintableString`, `Node.IA5String` | Character strings (`ArgumentException` for a character the type can't hold, an unpaired surrogate included) |
| `Node.String(UniversalTypes type, string)` | Any character string type, checked against its character set (`ArgumentException` otherwise) |
| `Node.UtcTime(DateTimeOffset)`, `Node.GeneralizedTime(DateTimeOffset)` | Times, written in UTC (`Z`); UTCTime only for years 1950 to 2049 |
| `Node.Sequence(...)`, `Node.Set(...)`, `Node.SetOf(...)` | SEQUENCE (also SEQUENCE OF), SET, SET OF |
| `Node.Create(Tag, byte[] contents)` | Any primitive value |
| `Node.Create(Tag, params Node[] nodes)` | Any constructed value |

The constructed factories take `params Node[]` or `IEnumerable<Node>`.

Tags:

```csharp
Node.Integer(5).Implicit(Tag.Context(0)); // [0] IMPLICIT INTEGER: 80 01 05
Node.Integer(5).Explicit(Tag.Context(1)); // [1] EXPLICIT INTEGER: A1 03 02 01 05
Node.Create(Tag.Application(5), [0x01, 0x02]);            // 45 02 01 02
Node.Create(Tag.Private(3), Node.Null(), Node.Boolean(false)); // E3 05 05 00 01 01 00
```

`Implicit` returns a copy with the tag replaced; `Explicit` wraps the node in a constructed one. `Node.Create(tag, contents)` copies the contents.

**Changing a tree.** Nodes don't change, so a change is a new node. `WithContents(bytes)` gives a primitive node with the same tag and other contents; `WithNodes(nodes)` a constructed node with the same tag and other inner nodes, with the length and the contents that follow from them. The node they are called on stays as it was.

```csharp
Node tree = Decoder.Decode(data)[0];                       // SEQUENCE { [0] { 5 }, SET { 7 } }
Node set = tree.Nodes![1];

Node changed = tree.WithNodes(
    tree.Nodes[0],                                         // kept: nodes can be shared between trees
    set.WithNodes(set.Nodes![0].WithContents([0x09]), Node.Integer(300)));

byte[] der = Encoder.Encode(changed);                      // 30 0E A0 03 02 01 05 31 07 02 01 09 02 02 01 2C
```

`Set` and `SetOf` differ only in the order DER and CER give them: SET components by tag, SET OF components by encoding.

```csharp
Node.SetOf(Node.Integer(300), Node.Integer(2)); // DER: 31 07 02 01 02 02 02 01 2C
Node.Set(Node.Utf8String("a"), Node.Boolean(true)); // DER: 31 06 01 01 FF 0C 01 61
```

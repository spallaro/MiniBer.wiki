*Names are written as in C#. In JavaScript, TypeScript and Dart they are the same with a small initial; in Go they are those of the package `miniber`, and what can fail returns an `error`. What differs is said where it does: see [JavaScript and TypeScript](JavaScript-and-TypeScript), [Go](Go) and [Dart](Dart).*

`Encoder.Encode` (JavaScript: the function `encode`) writes a node, or several, with the chosen rules, DER by default. In Go a node and a list of nodes have an `Encode` method, the function `miniber.Encode(rules, nodes...)` writes several nodes, and the rules are always given. In Dart the function `encode` takes a list of nodes, and a node has `node.encode()` too:

**C#**

```csharp
byte[] der = Encoder.Encode(node);                       // 30 12 30 0D 06 09 2A 86 48 86 F7 0D 01 01 01 05 00 80 01 05
byte[] cer = Encoder.Encode(node, EncodingRules.Cer);    // 30 80 30 80 06 09 ... 05 00 00 00 80 01 05 00 00
byte[] several = Encoder.Encode([Node.Null(), Node.Boolean(true)]); // 05 00 01 01 FF: one after another
```

**JavaScript / TypeScript**

```ts
const der = encode(node);                                   // 30 12 30 0D 06 09 2A 86 48 86 F7 0D 01 01 01 05 00 80 01 05
const cer = encode(node, EncodingRules.Cer);                // 30 80 30 80 06 09 ... 05 00 00 00 80 01 05 00 00
const several = encode([Node.null(), Node.boolean(true)]);  // 05 00 01 01 FF: one after another
```

**Go**

```go
der, err := node.Encode(miniber.DER)                                                     // 30 12 30 0D 06 09 2A 86 48 86 F7 0D 01 01 01 05 00 80 01 05
cer, err := node.Encode(miniber.CER)                                                     // 30 80 30 80 06 09 ... 05 00 00 00 80 01 05 00 00
several, err := miniber.Encode(miniber.DER, miniber.NewNull(), miniber.NewBoolean(true)) // 05 00 01 01 FF: one after another
```

**Dart**

```dart
final der = node.encode();                                     // 30 12 30 0D 06 09 2A 86 48 86 F7 0D 01 01 01 05 00 80 01 05
final cer = node.encode(EncodingRules.cer);                    // 30 80 30 80 06 09 ... 05 00 00 00 80 01 05 00 00
final several = encode([Node.asn1Null(), Node.boolean(true)]); // 05 00 01 01 FF: one after another
```

CER writes constructed values with indefinite lengths, and strings over 1000 octets as 1000-octet segments: a 2500-byte OCTET STRING becomes `24 80 04 82 03 E8 ...` (2516 bytes). The segments are OCTET STRINGs for every string type but BIT STRING, character strings included (X.690 8.23.6): a long UTF8String is `2C 80 04 82 03 E8 ...`.

A `[UNIVERSAL 0]` node without contents can't be an inner node of an indefinite length: its octets, `00 00`, are those that end it. Encoding it with CER throws `Asn1ParseException` (JavaScript: `Asn1ParseError`; Go: `*miniber.ParseError`).

Decoded nodes can be encoded again:

| Rules | Result |
|-------|--------|
| `Ber` | The original bytes, unchanged (identifier octets, non-minimal and indefinite lengths, constructed strings are kept). |
| `Der` | Definite minimal lengths, primitive strings, SET components sorted by tag and SET OF components by encoding. A decoded SET whose components already are in encoding order is left as it is: it may be a SET OF, which the node doesn't say. |
| `Cer` | Indefinite lengths for constructed encodings, strings over 1000 octets in 1000-octet segments, sorted SETs. |

**C#**

```csharp
Nodes ber = Decoder.Decode([0x30, 0x80, 0x01, 0x01, 0x01, 0x04, 0x81, 0x01, 0xAA, 0x00, 0x00]);

Encoder.Encode(ber, EncodingRules.Ber); // 30 80 01 01 01 04 81 01 AA 00 00: unchanged
Encoder.Encode(ber, EncodingRules.Der); // 30 06 01 01 01 04 01 AA: lengths normalized, BOOLEAN still 01
```

**JavaScript / TypeScript**

```ts
const ber = decode(Uint8Array.of(0x30, 0x80, 0x01, 0x01, 0x01, 0x04, 0x81, 0x01, 0xAA, 0x00, 0x00));

encode(ber, EncodingRules.Ber); // 30 80 01 01 01 04 81 01 AA 00 00: unchanged
encode(ber, EncodingRules.Der); // 30 06 01 01 01 04 01 AA: lengths normalized, BOOLEAN still 01
```

**Go**

```go
ber, err := miniber.Decode([]byte{0x30, 0x80, 0x01, 0x01, 0x01, 0x04, 0x81, 0x01, 0xAA, 0x00, 0x00}, 0)

ber.Encode(miniber.BER) // 30 80 01 01 01 04 81 01 AA 00 00: unchanged
ber.Encode(miniber.DER) // 30 06 01 01 01 04 01 AA: lengths normalized, BOOLEAN still 01
```

**Dart**

```dart
final ber = decode(Uint8List.fromList([0x30, 0x80, 0x01, 0x01, 0x01, 0x04, 0x81, 0x01, 0xAA, 0x00, 0x00]));

encode(ber, EncodingRules.ber); // 30 80 01 01 01 04 81 01 AA 00 00: unchanged
encode(ber);                    // 30 06 01 01 01 04 01 AA: lengths normalized, BOOLEAN still 01
```

Notes:

* The encoder doesn't rewrite the contents of primitive nodes: a BOOLEAN `01` decoded from BER stays `01` in DER, as above. Nodes built with the factory methods always have canonical contents. To normalize the values too, decode with a schema and encode again ([chapter 13](Encoding-with-a-schema)).
* Rules that depend on the type (SET sorting, string forms) also apply under an implicit tag, for nodes built with `Implicit()`: `Node.SetOf(...).Implicit(Tag.Context(0))` is sorted in DER. A decoded implicitly tagged node keeps its form, because its type is unknown without the schema.
* Nodes decoded with `DecodeOptions.NoData` are written back as tags and declared lengths only.

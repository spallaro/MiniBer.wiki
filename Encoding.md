`Encoder` writes nodes with the chosen rules, DER by default:

```csharp
byte[] der = Encoder.Encode(node);                       // 30 12 30 0D 06 09 2A 86 48 86 F7 0D 01 01 01 05 00 80 01 05
byte[] cer = Encoder.Encode(node, EncodingRules.Cer);    // 30 80 30 80 06 09 ... 05 00 00 00 80 01 05 00 00
byte[] several = Encoder.Encode([Node.Null(), Node.Boolean(true)]); // 05 00 01 01 FF: one after another
```

CER writes constructed values with indefinite lengths, and strings over 1000 octets as 1000-octet segments: a 2500-byte OCTET STRING becomes `24 80 04 82 03 E8 ...` (2516 bytes). The segments are OCTET STRINGs for every string type but BIT STRING, character strings included (X.690 8.23.6): a long UTF8String is `2C 80 04 82 03 E8 ...`.

Decoded nodes can be encoded again:

| Rules | Result |
|-------|--------|
| `Ber` | The original bytes, unchanged (identifier octets, non-minimal and indefinite lengths, constructed strings are kept). |
| `Der` | Definite minimal lengths, primitive strings, SET components sorted by tag and SET OF components by encoding. A decoded SET whose components already are in encoding order is left as it is: it may be a SET OF, which the node doesn't say. |
| `Cer` | Indefinite lengths for constructed encodings, strings over 1000 octets in 1000-octet segments, sorted SETs. |

```csharp
Nodes ber = Decoder.Decode([0x30, 0x80, 0x01, 0x01, 0x01, 0x04, 0x81, 0x01, 0xAA, 0x00, 0x00]);

Encoder.Encode(ber, EncodingRules.Ber); // 30 80 01 01 01 04 81 01 AA 00 00: unchanged
Encoder.Encode(ber, EncodingRules.Der); // 30 06 01 01 01 04 01 AA: lengths normalized, BOOLEAN still 01
```

Notes:

* The encoder doesn't rewrite the contents of primitive nodes: a BOOLEAN `01` decoded from BER stays `01` in DER, as above. Nodes built with the factory methods always have canonical contents. To normalize the values too, decode with a schema and encode again ([chapter 13](Encoding-with-a-schema)).
* Rules that depend on the type (SET sorting, string forms) also apply under an implicit tag, for nodes built with `Implicit()`: `Node.SetOf(...).Implicit(Tag.Context(0))` is sorted in DER. A decoded implicitly tagged node keeps its form, because its type is unknown without the schema.
* Nodes decoded with `DecodeOptions.NoData` are written back as tags and declared lengths only.

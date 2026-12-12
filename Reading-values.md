Readers decode the contents of the universal types. They don't check the tag, so they also work on implicitly tagged values (and on the wrong node, if you give them one); invalid contents throw `Asn1ParseException`.

```csharp
byte[] data = [
    0x30, 0x14,
        0x06, 0x03, 0x55, 0x04, 0x03,                         // OBJECT IDENTIFIER 2.5.4.3
        0x0C, 0x07, 0x4D, 0x69, 0x6E, 0x69, 0x42, 0x65, 0x72, // UTF8String "MiniBer"
        0x80, 0x01, 0x05,                                     // [0] IMPLICIT INTEGER 5
        0x01, 0x01, 0xFF                                      // BOOLEAN TRUE
];

Nodes seq = Decoder.Decode(data)[0].Nodes!;

string oid = seq[0].ReadObjectIdentifier(); // "2.5.4.3"
string name = seq[1].ReadString();          // "MiniBer"
int number = seq[2].ReadInt32();            // 5
bool flag = seq[3].ReadBoolean();           // true
```

| Reader | Returns | Notes |
|--------|---------|-------|
| `ReadBoolean()` | `bool` | Any non-zero octet is `true` (in BER). |
| `ReadInteger()` | `BigInteger` | Any size. |
| `ReadInt32()`, `ReadInt64()` | `int`, `long` | Throw if the value doesn't fit: `INTEGER of 9 octets doesn't fit an Int64`. |
| `ReadEnumerated()` | `int` | |
| `ReadNull()` | | Checks that the contents are empty. |
| `ReadReal()` | `double` | Binary (base 2, 8, 16) and decimal encodings, infinities, NaN, minus zero. Values beyond a double are rounded. |
| `ReadBitString()` | `BitString` | Primitive or constructed (BER segments are joined). |
| `ReadOctetString()` | `byte[]` | Primitive or constructed. The segments of a constructed string must be OCTET STRINGs (BIT STRINGs for a BIT STRING), or carry the tag of the string type itself: anything else throws. |
| `ReadObjectIdentifier()`, `ReadRelativeObjectIdentifier()` | `string` | Dotted: `1.2.840.113549`, `8571.3.2`. |
| `ReadString()` | `string` | By the node's universal tag: UTF8String, PrintableString, IA5String, BMPString, UniversalString... |
| `ReadString(UniversalTypes type)` | `string` | For implicitly tagged strings: `node.ReadString(UniversalTypes.IA5String)`. |
| `ReadUtcTime()` | `DateTimeOffset` | Years 50-99 are 19xx, 00-49 are 20xx. |
| `ReadGeneralizedTime()` | `DateTimeOffset` | Fractions of a second kept; without a zone, offset 0. |

**BIT STRING** values are `BitString` objects: the bits packed in `Bytes`, the first bit being the most significant bit of `Bytes[0]`, and `UnusedBits` (0 to 7) at the end of the last byte.

```csharp
BitString bits = Decoder.Decode([0x03, 0x02, 0x05, 0xA0])[0].ReadBitString();
bits.Length      // 3
bits[0]          // true
bits[1]          // false
bits.ToString()  // "101"

var four = new BitString([0xB0], unusedBits: 4); // "1011"; unusedBits out of 0..7 throws ArgumentOutOfRangeException
```

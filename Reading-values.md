*Names are written as in C#. In JavaScript, TypeScript and Dart they are the same with a small initial; in Go they are those of the package `miniber`, and what can fail returns an `error`. What differs is said where it does: see [JavaScript and TypeScript](JavaScript-and-TypeScript), [Go](Go) and [Dart](Dart).*

Readers decode the contents of the universal types. They don't check the tag, so they also work on implicitly tagged values (and on the wrong node, if you give them one); invalid contents throw `Asn1ParseException` (JavaScript: `Asn1ParseError`; in Go every reader returns the value and an `error`, a `*miniber.ParseError`).

**C#**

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

**JavaScript / TypeScript**

```ts
const data = Uint8Array.of(
    0x30, 0x14,
        0x06, 0x03, 0x55, 0x04, 0x03,                         // OBJECT IDENTIFIER 2.5.4.3
        0x0C, 0x07, 0x4D, 0x69, 0x6E, 0x69, 0x42, 0x65, 0x72, // UTF8String "MiniBer"
        0x80, 0x01, 0x05,                                     // [0] IMPLICIT INTEGER 5
        0x01, 0x01, 0xFF                                      // BOOLEAN TRUE
);

const seq = decode(data).get(0).nodes;

const oid = seq.get(0).readObjectIdentifier(); // "2.5.4.3"
const name = seq.get(1).readString();          // "MiniBer"
const number = seq.get(2).readInt32();         // 5
const flag = seq.get(3).readBoolean();         // true
```

**Go**

```go
data := []byte{
    0x30, 0x14,
    0x06, 0x03, 0x55, 0x04, 0x03, // OBJECT IDENTIFIER 2.5.4.3
    0x0C, 0x07, 0x4D, 0x69, 0x6E, 0x69, 0x42, 0x65, 0x72, // UTF8String "MiniBer"
    0x80, 0x01, 0x05, // [0] IMPLICIT INTEGER 5
    0x01, 0x01, 0xFF, // BOOLEAN TRUE
}

nodes, err := miniber.Decode(data, 0)
seq := nodes.At(0).Nodes()

oid, err := seq.At(0).ReadObjectIdentifier() // "2.5.4.3"
name, err := seq.At(1).ReadString()          // "MiniBer"
number, err := seq.At(2).ReadInt32()         // 5
flag, err := seq.At(3).ReadBoolean()         // true
```

**Dart**

```dart
final data = Uint8List.fromList([
  0x30, 0x14,
  0x06, 0x03, 0x55, 0x04, 0x03, // OBJECT IDENTIFIER 2.5.4.3
  0x0C, 0x07, 0x4D, 0x69, 0x6E, 0x69, 0x42, 0x65, 0x72, // UTF8String "MiniBer"
  0x80, 0x01, 0x05, // [0] IMPLICIT INTEGER 5
  0x01, 0x01, 0xFF, // BOOLEAN TRUE
]);

final seq = decode(data)[0].nodes!;

final oid = seq[0].readObjectIdentifier(); // "2.5.4.3"
final name = seq[1].readString();          // "MiniBer"
final number = seq[2].readInt32();         // 5
final flag = seq[3].readBoolean();         // true
```

| Reader | C# | JavaScript / TypeScript | Go | Dart | Notes |
|--------|----|-------------------------| --- | --- |-------|
| `ReadBoolean()` | `bool` | `boolean` | `bool` | `bool` | Any non-zero octet is `true` (in BER). |
| `ReadInteger()` | `BigInteger` | `bigint` | `*big.Int` | `BigInt` | Any size. |
| `ReadInt32()` | `int` | `number` | `int32` | `int` | Throws if the value doesn't fit 32 bits. |
| `ReadInt64()` | `long` | `bigint` | `int64` | | Throws if the value doesn't fit 64 bits: `INTEGER of 9 octets doesn't fit an Int64`. |
| `readNumber()` | | `number` | | `int`, as `readInt()` | JavaScript, and Dart with the name `readInt()`. Throws if the value is not one a `number` holds exactly (beyond 53 bits). |
| `ReadEnumerated()` | `int` | `number` | `int` | `int` | |
| `ReadNull()` | | | | | Checks that the contents are empty. |
| `ReadReal()` | `double` | `number` | `float64` | `double` | Binary (base 2, 8, 16) and decimal encodings, infinities, NaN, minus zero. Values beyond a double are rounded. |
| `ReadBitString()` | `BitString` | `BitString` | `miniber.BitString` | `BitString` | Primitive or constructed (BER segments are joined). |
| `ReadOctetString()` | `byte[]` | `Uint8Array` | `[]byte` | `Uint8List` | Primitive or constructed. The segments of a constructed string must be OCTET STRINGs (BIT STRINGs for a BIT STRING), or carry the tag of the string type itself: anything else throws. |
| `ReadObjectIdentifier()`, `ReadRelativeObjectIdentifier()` | `string` | `string` | `string`; `ReadRelativeOID()` | `String` | Dotted: `1.2.840.113549`, `8571.3.2`. |
| `ReadString()` | `string` | `string` | `string` | `String` | By the node's universal tag: UTF8String, PrintableString, IA5String, BMPString, UniversalString... |
| `ReadString(UniversalTypes type)` | `string` | `string` | `string`; `ReadStringAs(type)` | `String` | For implicitly tagged strings: `node.ReadString(UniversalTypes.IA5String)`. |
| `ReadUtcTime()` | `DateTimeOffset` | `Asn1Time` | `time.Time` | `Asn1Time` | Years 50-99 are 19xx, 00-49 are 20xx. |
| `ReadGeneralizedTime()` | `DateTimeOffset` | `Asn1Time` | `time.Time` | `Asn1Time` | Fractions of a second kept; without a zone, offset 0. |

**Numbers in JavaScript.** An INTEGER is read as a `bigint`, whatever its size: `readInteger()` gives `5n`. `readNumber()` and `readInt32()` give a `number`. Tag numbers, lengths and offsets are always numbers.

**Times in JavaScript.** A `Date` has milliseconds and no offset, so a time is an `Asn1Time`, which keeps what a `Date` would lose: the instant to the tenth of a microsecond (`unixTicks`, a `bigint`: the ticks of 100 nanoseconds since 1970) and the offset from UTC the value was written with (`offsetMinutes`). Its `date` is the `Date`, and `Asn1Time.fromDate(date)` makes one from a `Date`.

```ts
const time = decode(Uint8Array.of(0x17, 0x0D, 0x32, 0x36, 0x31, 0x31, 0x33, 0x30, 0x31, 0x30, 0x30, 0x30, 0x30, 0x30, 0x5A)).get(0).readUtcTime();
time.date           // the Date: 2026-11-30T10:00:00.000Z
time.offsetMinutes  // 0
time.toString()     // "2026-11-30T10:00:00Z"
```

**Times in Go.** A time is a `time.Time`, with the offset from UTC the value was written with, and a fraction as it was written, to the tenth of a microsecond.

**Numbers in Dart.** `readInteger()` gives a `BigInt`, whatever the size of the INTEGER. `readInt()` and `readInt32()` give an `int`: `readInt()` throws beyond 53 bits, as on the web an `int` is exact only up to there. There is no `readInt64()`.

**Times in Dart.** A `DateTime` has no offset, and on the web it stops at the millisecond, so a time is an `Asn1Time`, as in JavaScript: `unixTicks` is a `BigInt`, `offsetMinutes` is the offset the value was written with, `dateTime` is the `DateTime`, in UTC, and `Asn1Time.fromDateTime(value)` makes one from a `DateTime`.

**BIT STRING** values are `BitString` objects: the bits packed in `Bytes`, the first bit being the most significant bit of `Bytes[0]`, and `UnusedBits` (0 to 7) at the end of the last byte. A bit is `bits[index]` (JavaScript: `bits.get(index)`; Go: `bits.Bit(index)`, and the number of bits is `bits.Len()`; Dart: `bits[index]` and `bits.length`, with `bytes` and `unusedBits`).

**C#**

```csharp
BitString bits = Decoder.Decode([0x03, 0x02, 0x05, 0xA0])[0].ReadBitString();
bits.Length      // 3
bits[0]          // true
bits[1]          // false
bits.ToString()  // "101"

var four = new BitString([0xB0], unusedBits: 4); // "1011"; unusedBits out of 0..7 throws ArgumentOutOfRangeException
```

**JavaScript / TypeScript**

```ts
const bits = decode(Uint8Array.of(0x03, 0x02, 0x05, 0xA0)).get(0).readBitString();
bits.length      // 3
bits.get(0)      // true
bits.get(1)      // false
bits.toString()  // "101"

const four = new BitString(Uint8Array.of(0xB0), 4); // "1011"; unusedBits out of 0..7 throws RangeError
```

**Go**

```go
nodes, err := miniber.Decode([]byte{0x03, 0x02, 0x05, 0xA0}, 0)
bits, err := nodes.At(0).ReadBitString()
bits.Len()    // 3
bits.Bit(0)   // true
bits.Bit(1)   // false
fmt.Println(bits) // 101

four := miniber.BitString{Bytes: []byte{0xB0}, UnusedBits: 4} // "1011"
```

**Dart**

```dart
final bits = decode(Uint8List.fromList([0x03, 0x02, 0x05, 0xA0]))[0].readBitString();
bits.length; // 3
bits[0];     // true
bits[1];     // false
print(bits); // 101

final four = BitString(Uint8List.fromList([0xB0]), 4); // "1011"
```

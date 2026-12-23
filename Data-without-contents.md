*Names are written as in C#. In JavaScript, TypeScript and Dart they are the same with a small initial; in Go they are those of the package `miniber`, and what can fail returns an `error`. What differs is said where it does: see [JavaScript and TypeScript](JavaScript-and-TypeScript), [Go](Go) and [Dart](Dart).*

Some formats list tags and lengths without the values, e.g. EMV data object lists (DOL): `9F02 06` means "6 bytes of Amount, Authorised". `DecodeOptions.NoData` reads them:

**C#**

```csharp
Nodes dol = Decoder.Decode([0x9F, 0x02, 0x06, 0x9F, 0x1A, 0x02, 0x95, 0x05], DecodeOptions.NoData);
// 9F 02, Length 6 / 9F 1A, Length 2 / 95, Length 5; Contents are empty

byte[] again = Encoder.Encode(dol, EncodingRules.Ber); // 9F 02 06 9F 1A 02 95 05
```

**JavaScript / TypeScript**

```ts
const dol = decode(Uint8Array.of(0x9F, 0x02, 0x06, 0x9F, 0x1A, 0x02, 0x95, 0x05), DecodeOptions.NoData);
// 9F 02, length 6 / 9F 1A, length 2 / 95, length 5; contents are empty

const again = encode(dol, EncodingRules.Ber); // 9F 02 06 9F 1A 02 95 05
```

**Go**

```go
dol, err := miniber.Decode([]byte{0x9F, 0x02, 0x06, 0x9F, 0x1A, 0x02, 0x95, 0x05}, miniber.NoData)
// 9F 02, length 6 / 9F 1A, length 2 / 95, length 5; contents are empty

again, err := dol.Encode(miniber.BER) // 9F 02 06 9F 1A 02 95 05
```

**Dart**

```dart
final dol = decode(Uint8List.fromList([0x9F, 0x02, 0x06, 0x9F, 0x1A, 0x02, 0x95, 0x05]),
    options: DecodeOptions.noData);
// 9F 02, length 6 / 9F 1A, length 2 / 95, length 5; contents are empty

final again = encode(dol, EncodingRules.ber); // 9F 02 06 9F 1A 02 95 05
```

The encoder writes such nodes back as tags and declared lengths only.

With `RequireDer` or `RequireCer`, `NoData` still checks what identifier and length octets say by themselves: the form of each universal type, the length of BOOLEAN, INTEGER, ENUMERATED, NULL and BIT STRING, the end-of-contents octets out of place. The rules on contents can't be checked: the contents are not there.

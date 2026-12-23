*Names are written as in C#. In JavaScript, TypeScript and Dart they are the same with a small initial; in Go they are those of the package `miniber`, and what can fail returns an `error`. What differs is said where it does: see [JavaScript and TypeScript](JavaScript-and-TypeScript), [Go](Go) and [Dart](Dart).*

By default the decoder accepts any BER. `DecodeOptions.RequireDer` and `DecodeOptions.RequireCer` reject data that breaks the DER or CER rules, with an `Asn1ParseException` (JavaScript: `Asn1ParseError`; Go: a `*miniber.ParseError`) naming the X.690 clause and the offset; the messages are the same in the four libraries:

**C#**

```csharp
// BOOLEAN TRUE must be 0xFF in DER.
Decoder.Decode([0x01, 0x01, 0x01], DecodeOptions.RequireDer);
// Asn1ParseException: Not valid DER: BOOLEAN TRUE must be 0xFF, found 0x01 (11.1) (offset 0).

Decoder.Decode([0x30, 0x80, 0x05, 0x00, 0x00, 0x00], DecodeOptions.RequireDer);
// Asn1ParseException: Not valid DER: lengths must use the definite form (10.1) (offset 0).

Decoder.Decode([0x30, 0x02, 0x05, 0x00], DecodeOptions.RequireCer);
// Asn1ParseException: Not valid CER: constructed encodings must use the indefinite length form (9.1) (offset 0).
```

**JavaScript / TypeScript**

```ts
// BOOLEAN TRUE must be 0xFF in DER.
decode(Uint8Array.of(0x01, 0x01, 0x01), DecodeOptions.RequireDer);
// Asn1ParseError: Not valid DER: BOOLEAN TRUE must be 0xFF, found 0x01 (11.1) (offset 0).

decode(Uint8Array.of(0x30, 0x80, 0x05, 0x00, 0x00, 0x00), DecodeOptions.RequireDer);
// Asn1ParseError: Not valid DER: lengths must use the definite form (10.1) (offset 0).

decode(Uint8Array.of(0x30, 0x02, 0x05, 0x00), DecodeOptions.RequireCer);
// Asn1ParseError: Not valid CER: constructed encodings must use the indefinite length form (9.1) (offset 0).
```

**Go**

```go
// BOOLEAN TRUE must be 0xFF in DER.
_, err := miniber.Decode([]byte{0x01, 0x01, 0x01}, miniber.RequireDER)
// *miniber.ParseError: Not valid DER: BOOLEAN TRUE must be 0xFF, found 0x01 (11.1) (offset 0).

_, err = miniber.Decode([]byte{0x30, 0x80, 0x05, 0x00, 0x00, 0x00}, miniber.RequireDER)
// *miniber.ParseError: Not valid DER: lengths must use the definite form (10.1) (offset 0).

_, err = miniber.Decode([]byte{0x30, 0x02, 0x05, 0x00}, miniber.RequireCER)
// *miniber.ParseError: Not valid CER: constructed encodings must use the indefinite length form (9.1) (offset 0).
```

**Dart**

```dart
// BOOLEAN TRUE must be 0xFF in DER.
decode(Uint8List.fromList([0x01, 0x01, 0x01]), options: DecodeOptions.requireDer);
// Asn1ParseException: Not valid DER: BOOLEAN TRUE must be 0xFF, found 0x01 (11.1) (offset 0).

decode(Uint8List.fromList([0x30, 0x80, 0x05, 0x00, 0x00, 0x00]), options: DecodeOptions.requireDer);
// Asn1ParseException: Not valid DER: lengths must use the definite form (10.1) (offset 0).

decode(Uint8List.fromList([0x30, 0x02, 0x05, 0x00]), options: DecodeOptions.requireCer);
// Asn1ParseException: Not valid CER: constructed encodings must use the indefinite length form (9.1) (offset 0).
```

`RequireDer | RequireCer` throws `ArgumentException` (JavaScript: `RangeError`; Go: a `*miniber.ValueError`; Dart: `ArgumentError`).

Checked rules:

* Identifier octets: single octet for tag numbers below 31, no leading `0x80` in long tag numbers.
* Lengths: minimum number of octets; DER: definite form only; CER: indefinite form for constructed encodings, definite for primitive ones.
* BOOLEAN `00` or `FF`; INTEGER and ENUMERATED in the minimum number of octets; NULL empty; OBJECT IDENTIFIER and RELATIVE-OID without empty, truncated or `0x80`-padded subidentifiers; primitive or constructed form of each universal type; no end-of-contents octets out of an indefinite length.
* Strings: DER: primitive; CER: primitive up to 1000 octets, otherwise 1000-octet primitive segments. BIT STRING unused bits set to zero.
* UTCTime `YYMMDDHHMMSSZ`; GeneralizedTime `YYYYMMDDHHMMSS[.f]Z`, without trailing zeros in the fraction.
* REAL: binary in base 2 without a scaling factor, with an odd mantissa and the exponent in the fewest octets; decimal in the NR3 form (X.690 11.3).
* Characters: valid UTF-8 for UTF8String; BMPString and UniversalString of the right length, without surrogates in a BMPString; only the allowed characters in NumericString, PrintableString, IA5String and VisibleString (e.g. no `@` in a PrintableString). This is not a rule of DER or CER alone, but strictly valid data can't hold characters its type doesn't allow. Without a strict option these are found only when the value is read (UTF-8, lengths) or not at all (character sets).
* With a schema: an INTEGER must be within its value range, when the constraint is a single range such as `(1..1000)`, `(0..MAX)` or `(0..maxValue)` ([chapter 12](Decoding-with-a-schema)).
* REAL in decimal form: only the form of X.690 11.3.2, as `15.E-1` or `1.E+0` (NR3, no leading or trailing zeros in the mantissa, nothing in the exponent that can be left out). Without `RequireDer` or `RequireCer` a decimal REAL is read when it is a number of ISO 6093; `NaN`, `Infinity` and other words are refused in every case.
* EXTERNAL, EMBEDDED PDV and CHARACTER STRING must be constructed; TIME, DATE, TIME-OF-DAY, DATE-TIME, DURATION, OID-IRI and RELATIVE-OID-IRI must be primitive, the first five with visible ASCII characters and not empty, the last two with valid UTF-8. Universal tag numbers that are not assigned (15, and 37 and above) are refused.
* CER: the last segment of a string in segments must not be empty.
* SET components in tag order or in encoding order. Without the schema, SET and SET OF look the same, so either order is accepted.

Rules on contents apply to universal nodes only: the type of an implicitly tagged node (e.g. `[0] IMPLICIT INTEGER`) is unknown without the schema, so only its identifier and length octets are checked. `Decoder` doesn't check the rules that need the schema: contents of implicitly tagged values, omission of DEFAULT values (11.5), trailing zero bits of named-bit BIT STRINGs (11.2.2), SET versus SET OF order. `Asn1Schema.Decode` with the same options checks them ([chapter 12](Decoding-with-a-schema)).

*Names are written as in C#. In JavaScript, TypeScript and Dart they are the same with a small initial; in Go they are those of the package `miniber`, and what can fail returns an `error`. What differs is said where it does: see [JavaScript and TypeScript](JavaScript-and-TypeScript), [Go](Go) and [Dart](Dart).*

`Asn1Schema.Decode` reads data as a value of a type and gives an `Asn1Element`: named fields, typed values, and the node each value came from.

**C#**

```csharp
// data: the order encoded in chapter 13.
Asn1Element order = shop.Decode(data, "Order", DecodeOptions.RequireDer);

long id = order["id"]!.Int64;                          // 42
string customer = order["customer"]!.Text;             // "Mario Rossi"
bool express = order["express"]!.Boolean;              // false, from the DEFAULT (IsDefault is true)
string? status = order["status"]!.NamedValue;          // "shipped" (Int32: 1)
foreach (Asn1Element item in order["items"]!.Items)
{
    Console.WriteLine($"{item["code"]!.Text} x{item["quantity"]!.Int32}"); // A-100 x2, B-200 x1
}
string? paidWith = order["payment"]!.Choice;            // "cash"
string code = order.Get("items")!.Items[1]["code"]!.Text; // "B-200"
```

**JavaScript / TypeScript**

```ts
// data: the order encoded in chapter 13.
const order = shop.decode(data, "Order", DecodeOptions.RequireDer);

const id = order.field("id").number;                    // 42 (integer: 42n)
const customer = order.field("customer").text;          // "Mario Rossi"
const express = order.field("express").boolean;         // false, from the DEFAULT (isDefault is true)
const status = order.field("status").namedValue;        // "shipped" (number: 1)
for (const item of order.field("items").items) {
    console.log(`${item.field("code").text} x${item.field("quantity").number}`); // A-100 x2, B-200 x1
}
const paidWith = order.field("payment").choice;         // "cash"
const code = order.get("items").items[1].field("code").text; // "B-200"
```

**Go**

```go
// data: the order encoded in chapter 13.
order, err := shop.Decode(data, "Order", miniber.RequireDER)

id, err := order.Field("id").Int64()             // 42 (Integer: a *big.Int)
customer, err := order.Field("customer").Text()  // "Mario Rossi"
express, err := order.Field("express").Boolean() // false, from the DEFAULT (IsDefault is true)
status := order.Field("status").NamedValue()     // "shipped" (Int64: 1)
for _, item := range order.Field("items").Items() {
    code, _ := item.Field("code").Text()
    quantity, _ := item.Field("quantity").Int64()
    fmt.Printf("%s x%d\n", code, quantity) // A-100 x2, B-200 x1
}
paidWith := order.Field("payment").Choice()                     // "cash"
code, err := order.Get("items").Items()[1].Field("code").Text() // "B-200"
```

**Dart**

```dart
// data: the order encoded in chapter 13.
final order = shop.decode(data, 'Order', options: DecodeOptions.requireDer);

final id = order.field('id')!.number;              // 42 (integer: a BigInt)
final customer = order.field('customer')!.text;    // "Mario Rossi"
final express = order.field('express')!.boolean;   // false, from the DEFAULT (isDefault is true)
final status = order.field('status')!.namedValue;  // "shipped" (number: 1)
for (final item in order.field('items')!.items) {
  print('${item.field('code')!.text} x${item.field('quantity')!.number}'); // A-100 x2, B-200 x1
}
final paidWith = order.field('payment')!.choice;   // "cash"
final code = order.get('items')!.items[1].field('code')!.text; // "B-200"
```

`Decode` also takes an `Asn1Type` instead of the type name (in Go, `miniber.SchemaDecoder{Schema: shop, Options: options}.Decode(data, type)`, which has the limits of [chapter 8](Untrusted-data-and-errors) too). `Decode(node, type)` (JavaScript and Dart: `decodeNode(node, type)`; Go: `shop.DecodeNode(node, "Type", options)`) decodes a node already decoded, e.g. one of the nodes `TryParseSubNodes` gave for the contents of an OCTET STRING; `Decode(node, type, options)` does it with `RequireDer`, `RequireCer` or `CheckConstraints`, for the rules that need the schema. In Dart the options, the limits and the `definedBy` table are named arguments: `shop.decode(data, "Order", options: DecodeOptions.requireDer)`, `shop.decodeNode(node, "Order", options: DecodeOptions.checkConstraints)`.

What an `Asn1Element` gives. In Go it is a `*miniber.Element`, and what it gives are methods; those that read a value return it with an `error`, and all can be called on a `nil` element, which a name that doesn't exist gives. In Dart `field(name)` and `get(path)` give `null` for a name that doesn't exist, so what is read from them is written after a `!` or a `?.`:

| C# | JavaScript / TypeScript | Go | Dart | Meaning |
|----|-------------------------| --- | --- |---------|
| `Name` | `name` | `Name()` | `name` | The component name, or the type name for the outermost element. |
| `Type`, `Definition`, `Kind` | `type`, `definition`, `kind` | `Type()`, `Definition()`, `Kind()` | `type`, `definition`, `kind` | The type at this position (with its tag), the resolved definition, its kind. |
| `Node` | `node` | `Node()` | `node` | The node the value came from, with its `Offset`. |
| `Value` | `value` | `Value()`: a `bool`, a `*big.Int`, a `string`, a `[]byte`, a `miniber.BitString`, a `time.Time`, a `*miniber.Node` | `value`: a `bool`, a `BigInt`, a `String`, a `Uint8List`, a `BitString`, an `Asn1Time`, a `Node` | The value as an object. C#: `bool`, `BigInteger` (INTEGER and ENUMERATED), `string`, `byte[]`, `BitString`, `DateTimeOffset`. JavaScript: `boolean`, `bigint`, `string`, `Uint8Array`, `BitString`, `Asn1Time`. In both a `Node` for ANY and open types, and `null` for NULL and for constructed types. |
| `Boolean`, `Text`, `Bytes`, `Bits`, `ObjectIdentifier`, `Real` | `boolean`, `text`, `bytes`, `bits`, `objectIdentifier`, `real` | `Boolean()`, `Text()`, `Bytes()`, `Bits()`, `ObjectIdentifier()`, `Real()`: the wrong one returns a `*miniber.ValueError` | `boolean`, `text`, `bytes`, `bits`, `objectIdentifier`, `real`: the wrong one throws `StateError` | The value, typed. The wrong one throws `InvalidOperationException` (JavaScript: `TypeError`): `customer is UTF8String, not BOOLEAN.` |
| `Integer`, `Int32`, `Int64` | `integer`, `number` | `Integer()` (a `*big.Int`), `Int64()` | `integer` (a `BigInt`), `number` (an `int`, which throws `Asn1ParseException` beyond 53 bits) | An INTEGER or ENUMERATED: C# as `BigInteger`, `int` or `long`; JavaScript as `bigint` or `number`. `Int32`, `Int64` and `number` throw `Asn1ParseException` (`Asn1ParseError`) when the value in the data doesn't fit them. |
| `Time` | `time` | `Time()` (a `time.Time`) | `time` (an `Asn1Time`) | A `DateTimeOffset`; JavaScript: an `Asn1Time` ([chapter 5](Reading-values)). |
| `NamedValue`, `NamedBits` | `namedValue`, `namedBits` | `NamedValue()`, `NamedBits()` | `namedValue`, `namedBits` | The name of an INTEGER or ENUMERATED value; the names of the bits set in a BIT STRING. |
| `Fields`, `this[name]` | `fields`, `field(name)` | `Fields()`, `Field(name)` | `fields`, `field(name)` | SEQUENCE and SET components; `element["name"]` (`element.field("name")`) is `null` for a name that doesn't exist. |
| `Items` | `items` | `Items()` | `items` | SEQUENCE OF and SET OF elements. |
| `Choice`, `Chosen` | `choice`, `chosen` | `Choice()`, `Chosen()` | `choice`, `chosen` | The name of the chosen CHOICE alternative and its element. |
| `IsDefault` | `isDefault` | `IsDefault()` | `isDefault` | `true` for an absent component given with its DEFAULT value. |
| `DefinedValue` | `definedValue` | `DefinedValue()` | `definedValue` | The value decoded with the type found for it: of an ANY DEFINED BY or an open type, and the value inside an OCTET STRING with `CONTAINING` (see below). |
| `UnknownExtensions` | `unknownExtensions` | `UnknownExtensions()` | `unknownExtensions` | Components of later versions of the type, as nodes. |
| `Get("a.b.c")` | `get("a.b.c")` | `Get("a.b.c")` | `get("a.b.c")` | An element by path; `null` if a step is missing. CHOICE alternatives are steps too: `order.Get("payment.cash")`. |

`Text` also works on time types, giving the encoded text (`20600101000000Z`). `ToString()` gives the whole value in a notation close to ASN.1, for logs and debugging; an INTEGER longer than 64 octets is written as its size (`<INTEGER, 300000 bytes>`).

* Tags: explicit and implicit tags of the schema are applied and checked, also through references; untagged CHOICE values are matched by tag. SEQUENCE, SET, SEQUENCE OF and SET OF values must be constructed, also under an implicit tag.
* OPTIONAL and DEFAULT: an absent OPTIONAL component is not in `Fields` (`this[name]` gives `null`); an absent DEFAULT component is given with its default value and `IsDefault`. The value is the one written in the module: a BOOLEAN, a number or a named number, an OBJECT IDENTIFIER, a string, the bits of a BIT STRING (digits or names), the bytes of an OCTET STRING, a REAL (`0`, `3.14`, `1.5E3`, `PLUS-INFINITY`, `{ mantissa 5, base 10, exponent -1 }`), and the values with other values inside: a SEQUENCE or SET (`{ x 1, y 2 }`), a list (`{ 1, 2, 3 }`), a CHOICE (`flag : TRUE`), also given by the name of a value of the module (`origin`). For a REAL and for the values with values inside, the element is read from a node built from the value, so it has `Fields`, `Items`, `Chosen` and `Node` as one in the data; a value equal to it is not written by `Encode`, and is refused by `RequireDer`. A DEFAULT that is not a value of its type gives an element without a value.
* Extensions: components and CHOICE alternatives of later versions are kept (`UnknownExtensions`, a `Chosen` with a null `Choice`) and encoded back.
* ENUMERATED: a value that is not one of the items throws, unless the type is extensible (`...`): then it is kept, with a null `NamedValue`.
* Errors name the path of the value, e.g. `Order: component customer ([1] IMPLICIT UTF8String) is missing (offset 0).`

**Strict rules.** With `RequireDer`/`RequireCer`, the rules that need the schema are checked too: contents of implicitly tagged values, DEFAULT values not encoded, named-bit BIT STRINGs without trailing zero bits (unless a SIZE constraint applies), SET components in tag order and SET OF components in encoding order, also under implicit tags (e.g. CMS `signedAttrs`). An INTEGER must also be within its value range: `INTEGER (1..1000)` rejects 5000 with `the INTEGER is out of the range (1..1000)`. Only single ranges are interpreted, with numbers, `MIN`, `MAX` or INTEGER value references as bounds, at the position and through references; extensible ranges (`(1..10, ...)`), unions and the other constraints are not.

**C#**

```csharp
// S ::= SEQUENCE { a INTEGER, b BOOLEAN DEFAULT FALSE }, AUTOMATIC TAGS, with b written as FALSE.
schema.Decode([0x30, 0x06, 0x80, 0x01, 0x01, 0x81, 0x01, 0x00], "S", DecodeOptions.RequireDer);
// Asn1ParseException: S.b: Not valid DER: a value equal to the DEFAULT must not be encoded (11.5) (offset 5).
```

**JavaScript / TypeScript**

```ts
// S ::= SEQUENCE { a INTEGER, b BOOLEAN DEFAULT FALSE }, AUTOMATIC TAGS, with b written as FALSE.
schema.decode(Uint8Array.of(0x30, 0x06, 0x80, 0x01, 0x01, 0x81, 0x01, 0x00), "S", DecodeOptions.RequireDer);
// Asn1ParseError: S.b: Not valid DER: a value equal to the DEFAULT must not be encoded (11.5) (offset 5).
```

**Go**

```go
// S ::= SEQUENCE { a INTEGER, b BOOLEAN DEFAULT FALSE }, AUTOMATIC TAGS, with b written as FALSE.
_, err = schema.Decode([]byte{0x30, 0x06, 0x80, 0x01, 0x01, 0x81, 0x01, 0x00}, "S", miniber.RequireDER)
// *miniber.ParseError: S.b: Not valid DER: a value equal to the DEFAULT must not be encoded (11.5) (offset 5).
```

**Dart**

```dart
// S ::= SEQUENCE { a INTEGER, b BOOLEAN DEFAULT FALSE }, AUTOMATIC TAGS, with b written as FALSE.
schema.decode(Uint8List.fromList([0x30, 0x06, 0x80, 0x01, 0x01, 0x81, 0x01, 0x00]), 'S', options: DecodeOptions.requireDer);
// Asn1ParseException: S.b: Not valid DER: a value equal to the DEFAULT must not be encoded (11.5) (offset 5).
```

**Constraints.** `DecodeOptions.CheckConstraints` checks the values against the constraints of their types, with or without a strict option:

**C#**

```csharp
// Key ::= OCTET STRING (SIZE (16)), given 2 octets.
schema.Decode(data, "Key", DecodeOptions.CheckConstraints);
// Asn1ParseException: Key: the size 2 is not allowed by the constraint (SIZE (16)) (offset 0).
```

**JavaScript / TypeScript**

```ts
// Key ::= OCTET STRING (SIZE (16)), given 2 octets.
schema.decode(data, "Key", DecodeOptions.CheckConstraints);
// Asn1ParseError: Key: the size 2 is not allowed by the constraint (SIZE (16)) (offset 0).
```

**Go**

```go
// Key ::= OCTET STRING (SIZE (16)), given 2 octets.
_, err = schema.Decode(data, "Key", miniber.CheckConstraints)
// *miniber.ParseError: Key: the size 2 is not allowed by the constraint (SIZE (16)) (offset 0).
```

**Dart**

```dart
// Key ::= OCTET STRING (SIZE (16)), given 2 octets.
schema.decode(data, 'Key', options: DecodeOptions.checkConstraints);
// Asn1ParseException: Key: the size 2 is not allowed by the constraint (SIZE (16)) (offset 0).
```

| Constraint | Example | Checked on |
|------------|---------|------------|
| Single values and ranges | `(1..10)`, `(0 <.. 10)`, `("yes" \| "no")`, `(TRUE)` | INTEGER, character strings, BOOLEAN |
| SIZE | `(SIZE (16))`, `SEQUENCE (SIZE (1..5)) OF` | Octets, bits, characters, elements |
| Permitted alphabet | `(FROM ("A".."Z" \| "0".."9"))` | Every character of a string |
| Inner subtyping | `(WITH COMPONENT (0..9))`, `(WITH COMPONENTS { ..., age (18..MAX) PRESENT, email ABSENT })` | Elements of a list; components of a SEQUENCE, SET or CHOICE |
| Contained subtype | `(Small)`, `(INCLUDES Small \| 100..MAX)` | The constraints of the other type |
| Set arithmetic | `(1 \| 3 \| 5..7)`, `(SIZE (2..4) ^ FROM ("A".."Z"))`, `(10..19 EXCEPT 13)`, `(ALL EXCEPT 0)` | Unions, intersections, exclusions |

* Bounds and single values can be numbers, strings of one character, `MIN`, `MAX`, the named numbers of the type or the items of the ENUMERATED (`Level (low..mid)`, `Color (red | green)`), and the names of INTEGER or OBJECT IDENTIFIER values; a named number comes before a value with the same name. Constraints written at the position and at the types it refers to are all checked.
* The message says what was not allowed: `Plate: the character '1' is not allowed by the constraint (SIZE (2..4) ^ FROM ("A".."Z"))`.
* Only a definite violation rejects a value. What can't be decided is accepted: values outside the root of an extensible constraint (`(1..10, ...)`: they may come from a later version), `PATTERN`, user-defined (`CONSTRAINED BY`), contents (`CONTAINING`) and table constraints, and any text the parser doesn't understand.
* Generated code takes the option too ([chapter 14](Generated-code)): `Order.Decode(data, DecodeOptions.CheckConstraints)`. Without a schema (`Decoder.Decode`) it has no effect.
* When encoding, the same check is asked with a fourth argument: `schema.Encode("Order", value, EncodingRules.Der, checkConstraints: true)` (JavaScript: `schema.encode("Order", value, EncodingRules.Der, true)`) throws `ArgumentException` (`RangeError`) for a value its constraints don't allow. In Dart it is a named argument, `schema.encode("Order", value, checkConstraints: true)`, and the error is an `ArgumentError`.

**REAL.** `Real` reads a REAL as a `double` (JavaScript: a `number`): `element["weight"]!.Real` (`Value` is the node of the REAL). With `RequireDer` or `RequireCer` its encoding must be the canonical one: base 2, an odd mantissa, the exponent in the fewest octets.

**DATE, TIME-OF-DAY, DATE-TIME.** Their value is the text (`Text`); `Time` reads a DATE (at midnight) and a DATE-TIME as a `DateTimeOffset` with offset 0 (JavaScript and Dart: an `Asn1Time`), and `TimeOfDay` a TIME-OF-DAY as a `TimeSpan` (JavaScript: the seconds since midnight, a `number`; Dart: the same, an `int`). The digits are read with or without the separators of the value notation (`1985-11-06` or `19851106`). To encode them, give the text. DURATION is text only.

**ANY DEFINED BY.** Without more information, an ANY value stays a node (`Value` is a `Node`). Pass `definedBy`, a table from the value of the identifying component (an OBJECT IDENTIFIER, or an INTEGER as text) to a type, to decode it. In C# it is a dictionary and an argument of `Decode`; in JavaScript an object or a `Map`, given in the settings beside the options and the limits:

**C#**

```csharp
Asn1Schema alg = Asn1Schema.Parse(@"A DEFINITIONS ::= BEGIN
    AlgorithmIdentifier ::= SEQUENCE { algorithm OBJECT IDENTIFIER, parameters ANY DEFINED BY algorithm OPTIONAL }
    Curve ::= OBJECT IDENTIFIER
END");

var parameters = new Dictionary<string, Asn1Type>
{
    ["1.2.840.10045.2.1"] = alg.GetType("Curve"), // id-ecPublicKey: the parameters are a curve
};

Asn1Element a = alg.Decode(data, "AlgorithmIdentifier", definedBy: parameters);
string curve = a["parameters"]!.DefinedValue!.ObjectIdentifier; // "1.2.840.10045.3.1.7"
```

**JavaScript / TypeScript**

```ts
const alg = Asn1Schema.parse(`A DEFINITIONS ::= BEGIN
    AlgorithmIdentifier ::= SEQUENCE { algorithm OBJECT IDENTIFIER, parameters ANY DEFINED BY algorithm OPTIONAL }
    Curve ::= OBJECT IDENTIFIER
END`);

const a = alg.decode(data, "AlgorithmIdentifier", {
    definedBy: { "1.2.840.10045.2.1": alg.getType("Curve") },      // id-ecPublicKey: the parameters are a curve
});
const curve = a.field("parameters").definedValue.objectIdentifier; // "1.2.840.10045.3.1.7"
```

In Go the table is a field of a `miniber.SchemaDecoder`, which decodes with a `*miniber.Type`:

**Go**

```go
alg, err := miniber.ParseSchema(`A DEFINITIONS ::= BEGIN
    AlgorithmIdentifier ::= SEQUENCE { algorithm OBJECT IDENTIFIER, parameters ANY DEFINED BY algorithm OPTIONAL }
    Curve ::= OBJECT IDENTIFIER
END`)

curveType, err := alg.Type("Curve")
algorithmIdentifier, err := alg.Type("AlgorithmIdentifier")
decoder := miniber.SchemaDecoder{Schema: alg, DefinedBy: map[string]*miniber.Type{
    "1.2.840.10045.2.1": curveType, // id-ecPublicKey: the parameters are a curve
}}
a, err := decoder.Decode(data, algorithmIdentifier)
curve, err := a.Field("parameters").DefinedValue().ObjectIdentifier() // "1.2.840.10045.3.1.7"
```

In Dart it is a `Map`, and a named argument of `decode`:

**Dart**

```dart
final alg = Asn1Schema.parse(['''A DEFINITIONS ::= BEGIN
    AlgorithmIdentifier ::= SEQUENCE { algorithm OBJECT IDENTIFIER, parameters ANY DEFINED BY algorithm OPTIONAL }
    Curve ::= OBJECT IDENTIFIER
END''']);

final a = alg.decode(data, 'AlgorithmIdentifier', definedBy: {
  '1.2.840.10045.2.1': alg.getType('Curve'), // id-ecPublicKey: the parameters are a curve
});
final curve = a.field('parameters')!.definedValue!.objectIdentifier; // "1.2.840.10045.3.1.7"
```

**Types found in the object sets.** Modules written with information objects (as those of RFC 5912) say themselves which type goes with which identifier: no table is needed. The value of an open type with a table constraint is decoded with the type the object set gives for the identifying component, and so is the value inside an `OCTET STRING (CONTAINING ...)`:

**C#**

```csharp
Asn1Schema pkix = Asn1Schema.Parse(@"M DEFINITIONS ::= BEGIN
    EXTENSION ::= CLASS { &id OBJECT IDENTIFIER UNIQUE, &ExtnType }
        WITH SYNTAX { SYNTAX &ExtnType IDENTIFIED BY &id }
    Extension ::= SEQUENCE {
        extnID     EXTENSION.&id({CertExtensions}),
        critical   BOOLEAN DEFAULT FALSE,
        extnValue  OCTET STRING (CONTAINING EXTENSION.&ExtnType({CertExtensions}{@extnID}))
    }
    ext-BasicConstraints EXTENSION ::= { SYNTAX BasicConstraints IDENTIFIED BY { 2 5 29 19 } }
    CertExtensions EXTENSION ::= { ext-BasicConstraints, ... }
    BasicConstraints ::= SEQUENCE { cA BOOLEAN DEFAULT FALSE, pathLenConstraint INTEGER (0..MAX) OPTIONAL }
END");

Asn1Element extension = pkix.Decode(data, "Extension");
string id = extension["extnID"]!.ObjectIdentifier;                 // "2.5.29.19"
byte[] bytes = extension["extnValue"]!.Bytes;                      // the OCTET STRING, as always
bool ca = extension["extnValue"]!.DefinedValue!["cA"]!.Boolean;    // the BasicConstraints inside it
```

**JavaScript / TypeScript**

```ts
const pkix = Asn1Schema.parse(`M DEFINITIONS ::= BEGIN
    EXTENSION ::= CLASS { &id OBJECT IDENTIFIER UNIQUE, &ExtnType }
        WITH SYNTAX { SYNTAX &ExtnType IDENTIFIED BY &id }
    Extension ::= SEQUENCE {
        extnID     EXTENSION.&id({CertExtensions}),
        critical   BOOLEAN DEFAULT FALSE,
        extnValue  OCTET STRING (CONTAINING EXTENSION.&ExtnType({CertExtensions}{@extnID}))
    }
    ext-BasicConstraints EXTENSION ::= { SYNTAX BasicConstraints IDENTIFIED BY { 2 5 29 19 } }
    CertExtensions EXTENSION ::= { ext-BasicConstraints, ... }
    BasicConstraints ::= SEQUENCE { cA BOOLEAN DEFAULT FALSE, pathLenConstraint INTEGER (0..MAX) OPTIONAL }
END`);

const extension = pkix.decode(data, "Extension");
const id = extension.field("extnID").objectIdentifier;                    // "2.5.29.19"
const bytes = extension.field("extnValue").bytes;                         // the OCTET STRING, as always
const ca = extension.field("extnValue").definedValue.field("cA").boolean; // the BasicConstraints inside it
```

**Go**

```go
pkix, err := miniber.ParseSchema(`M DEFINITIONS ::= BEGIN
    EXTENSION ::= CLASS { &id OBJECT IDENTIFIER UNIQUE, &ExtnType }
        WITH SYNTAX { SYNTAX &ExtnType IDENTIFIED BY &id }
    Extension ::= SEQUENCE {
        extnID     EXTENSION.&id({CertExtensions}),
        critical   BOOLEAN DEFAULT FALSE,
        extnValue  OCTET STRING (CONTAINING EXTENSION.&ExtnType({CertExtensions}{@extnID}))
    }
    ext-BasicConstraints EXTENSION ::= { SYNTAX BasicConstraints IDENTIFIED BY { 2 5 29 19 } }
    CertExtensions EXTENSION ::= { ext-BasicConstraints, ... }
    BasicConstraints ::= SEQUENCE { cA BOOLEAN DEFAULT FALSE, pathLenConstraint INTEGER (0..MAX) OPTIONAL }
END`)

extension, err := pkix.Decode(data, "Extension", 0)
extnID, err := extension.Field("extnID").ObjectIdentifier()                  // "2.5.29.19"
octets, err := extension.Field("extnValue").Bytes()                          // the OCTET STRING, as always
ca, err := extension.Field("extnValue").DefinedValue().Field("cA").Boolean() // the BasicConstraints inside it
```

**Dart**

```dart
final pkix = Asn1Schema.parse(['''M DEFINITIONS ::= BEGIN
    EXTENSION ::= CLASS { &id OBJECT IDENTIFIER UNIQUE, &ExtnType }
        WITH SYNTAX { SYNTAX &ExtnType IDENTIFIED BY &id }
    Extension ::= SEQUENCE {
        extnID     EXTENSION.&id({CertExtensions}),
        critical   BOOLEAN DEFAULT FALSE,
        extnValue  OCTET STRING (CONTAINING EXTENSION.&ExtnType({CertExtensions}{@extnID}))
    }
    ext-BasicConstraints EXTENSION ::= { SYNTAX BasicConstraints IDENTIFIED BY { 2 5 29 19 } }
    CertExtensions EXTENSION ::= { ext-BasicConstraints, ... }
    BasicConstraints ::= SEQUENCE { cA BOOLEAN DEFAULT FALSE, pathLenConstraint INTEGER (0..MAX) OPTIONAL }
END''']);

final extension = pkix.decode(data, 'Extension');
final id = extension.field('extnID')!.objectIdentifier;                      // "2.5.29.19"
final bytes = extension.field('extnValue')!.bytes;                           // the OCTET STRING, as always
final ca = extension.field('extnValue')!.definedValue!.field('cA')!.boolean; // the BasicConstraints inside it
```

`Value` (and `Bytes`) is what it was: the node of an open type, the bytes of an OCTET STRING. `DefinedValue` is the value read with the type found, or null when there is none: an identifier the set doesn't have, an object without that type. The same holds for `values SET OF ATTRIBUTE.&Type({Set}{@type})` (each item has its `DefinedValue`), for a contents constraint with a plain type (`OCTET STRING (CONTAINING BasicConstraints)`, also on a BIT STRING of whole octets), and inside parameterized types (`Extensions{{CertExtensions}}`). A `definedBy` table given to `Decode` is asked first, also for open types.

`FromJson` and `FromXml` read these values back: the type is found the same way, from the identifying component, wherever it is in the text. Where a value is expected, the hexadecimal digits of an encoding are still read (in JSON, when the type has no values that are strings: there a string is the value).

A value that is not of the type found doesn't stop decoding: `DefinedValue` stays null. With `DecodeOptions.CheckConstraints` it is an error, as is an identifier that is not in an object set without `...`. Contents constraints inside one another are followed for 16 levels.

**With the dynamic keyword (C#).** `AsDynamic()` gives the same value for C# `dynamic`: components are read as members, and give plain values instead of elements.

**C#**

```csharp
dynamic order = shop.Decode(data, "Order").AsDynamic()!;

int id = order.id;                        // 42
string customer = order.customer;         // "Mario Rossi"
bool express = order.express;             // false, from the DEFAULT
string status = order.status;             // "shipped": an ENUMERATED is the name of its item
foreach (dynamic item in order.items)     // a List
{
    Console.WriteLine($"{item.code} x{item.quantity}");
}
string? paidWith = order.payment?.Choice; // "cash"; order.payment is null when absent
```

| ASN.1 | Value |
|-------|-------|
| SEQUENCE, SET, CHOICE | `Asn1Dynamic`: a member per component or alternative |
| SEQUENCE OF, SET OF | `List<object?>` of the values |
| INTEGER | `int` when it fits, else `long`, else `BigInteger`: assigning it to an `int`, a `long` or a `BigInteger` works whenever the value fits |
| ENUMERATED | The name of the item (`string`); the number for an item of a later version |
| BOOLEAN, NULL | `bool`, `Asn1Null.Value` |
| Character strings, OBJECT IDENTIFIER, RELATIVE-OID | `string` |
| OCTET STRING | `byte[]` |
| BIT STRING | `BitString`; with named bits, the `List<string>` of the bits set |
| UTCTime, GeneralizedTime | `DateTimeOffset` |
| REAL | `double` |
| ANY, open types | A `Node`, or the decoded value with a `definedBy` table or an object set of the schema |

* A name that is not a C# identifier is written with an underscore for the hyphen, or as the generated classes spell it: `ship-to` is `order.ship_to`, `order.shipTo` or `order.ShipTo`.
* An absent OPTIONAL component is `null`, and so is a CHOICE alternative that was not chosen. A name that is not a component of the type throws `RuntimeBinderException`: a typo is an error, not an absent value.
* `Asn1Dynamic` has two members of its own: `Choice`, the name of the chosen alternative of a CHOICE, and `Element`, the `Asn1Element` behind it (to encode the value again, or to reach the node and the type).
* This part is optional, and has a cost: nothing is checked at compile time, and `dynamic` doesn't work in applications published with Native AOT (the compiler warns, IL3050, where `AsDynamic()` is called). On .NET Framework the project needs a reference to `Microsoft.CSharp`, as for any use of `dynamic`. The rest of the library doesn't depend on it.

**As plain values (JavaScript / TypeScript).** `Asn1Codec` gives the value of a type as plain objects, arrays, strings and numbers, and takes the same to encode:

```ts
const codec = new Asn1Codec(shop, "Order");
const order = codec.decode(data);

order.customer                            // "Mario Rossi"
order.express                             // false, from the DEFAULT
order.status                              // "shipped": an ENUMERATED is the name of its item
order.items[1].code                       // "B-200"
"cash" in order.payment                   // true: a CHOICE is an object with one member, the alternative

const again = codec.encode({ ...order, customer: "Anna Bianchi" });
```

The values are those of the TypeScript types of [chapter 14](Generated-code), which describe them to the compiler: the table "ASN.1 and TypeScript" there says what each type gives. `fromElement(element)` gives the plain value of an element already decoded.

In Go the plain values are structs, read and written by a `miniber.Codec`: see [chapter 14](Generated-code).

In Dart they are objects of the classes the `generate` command writes: see [chapter 14](Generated-code).

**A real example: an X.509 certificate**, with the RFC 5280 modules:

**C#**

```csharp
Asn1Schema pkix = Asn1Schema.Parse(
    File.ReadAllText("PKIX1Explicit88.asn"),
    File.ReadAllText("PKIX1Implicit88.asn"));

Asn1Element certificate = pkix.Decode(cert.RawData, "Certificate", DecodeOptions.RequireDer);

int version = certificate.Get("tbsCertificate.version")!.Int32;                    // 2 (NamedValue: "v3")
DateTimeOffset notAfter = certificate.Get("tbsCertificate.validity.notAfter")!.Time; // through the Time CHOICE
foreach (Asn1Element extension in certificate.Get("tbsCertificate.extensions")!.Items)
{
    string id = extension["extnID"]!.ObjectIdentifier;
    bool critical = extension["critical"]!.Boolean;                                // FALSE if absent (IsDefault)
}
```

**JavaScript / TypeScript**

```ts
// explicit88, implicit88: the texts of PKIX1Explicit88.asn and PKIX1Implicit88.asn; der: the certificate
const pkix = Asn1Schema.parse(explicit88, implicit88);

const certificate = pkix.decode(der, "Certificate", DecodeOptions.RequireDer);

const version = certificate.get("tbsCertificate.version").number;                // 2 (namedValue: "v3")
const notAfter = certificate.get("tbsCertificate.validity.notAfter").time.date;  // through the Time CHOICE
for (const extension of certificate.get("tbsCertificate.extensions").items) {
    const id = extension.field("extnID").objectIdentifier;
    const critical = extension.field("critical").boolean;                        // FALSE if absent (isDefault)
}
```

**Go**

```go
// explicit88, implicit88: the texts of PKIX1Explicit88.asn and PKIX1Implicit88.asn; der: the certificate
pkix, err := miniber.ParseSchema(explicit88, implicit88)

certificate, err := pkix.Decode(der, "Certificate", miniber.RequireDER)

version, err := certificate.Get("tbsCertificate.version").Int64()           // 2 (NamedValue: "v3")
notAfter, err := certificate.Get("tbsCertificate.validity.notAfter").Time() // through the Time CHOICE
for _, extension := range certificate.Get("tbsCertificate.extensions").Items() {
    id, _ := extension.Field("extnID").ObjectIdentifier()
    critical, _ := extension.Field("critical").Boolean() // FALSE if absent (IsDefault)
    fmt.Println(id, critical)
}
```

**Dart**

```dart
// explicit88, implicit88: the texts of PKIX1Explicit88.asn and PKIX1Implicit88.asn; der: the certificate
final pkix = Asn1Schema.parse([explicit88, implicit88]);

final certificate = pkix.decode(der, 'Certificate', options: DecodeOptions.requireDer);

final version = certificate.get('tbsCertificate.version')!.number;                   // 2 (namedValue: "v3")
final notAfter = certificate.get('tbsCertificate.validity.notAfter')!.time.dateTime; // through the Time CHOICE
for (final extension in certificate.get('tbsCertificate.extensions')!.items) {
  final id = extension.field('extnID')!.objectIdentifier;
  final critical = extension.field('critical')!.boolean;                             // FALSE if absent (isDefault)
}
```

Values of open types (information object fields: see "Types found in the object sets" above), of types from modules not given, of EXTERNAL and EMBEDDED PDV are kept as nodes. The other constraints are checked with `DecodeOptions.CheckConstraints` (above), and when encoding only if asked. The character sets of PrintableString, IA5String and the like are checked only with `RequireDer`/`RequireCer` ([chapter 6](Strict-DER-and-CER)), also under implicit tags. An OPTIONAL ANY or open type followed by other components takes the next value, whatever its tag.

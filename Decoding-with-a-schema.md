`Asn1Schema.Decode` reads data as a value of a type and gives an `Asn1Element`: named fields, typed values, and the node each value came from.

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

`Decode` also takes an `Asn1Type` instead of the type name. `Decode(node, type)` decodes a node already decoded, e.g. one of the nodes `TryParseSubNodes` gave for the contents of an OCTET STRING; `Decode(node, type, options)` does it with `RequireDer`, `RequireCer` or `CheckConstraints`, for the rules that need the schema.

What an `Asn1Element` gives:

| Member | Meaning |
|--------|---------|
| `Name` | The component name, or the type name for the outermost element. |
| `Type`, `Definition`, `Kind` | The type at this position (with its tag), the resolved definition, its kind. |
| `Node` | The node the value came from, with its `Offset`. |
| `Value` | The value as an object: `bool`, `BigInteger` (INTEGER and ENUMERATED), `string`, `byte[]`, `BitString`, `DateTimeOffset`, a `Node` for ANY and open types; `null` for NULL and for constructed types. |
| `Boolean`, `Integer`, `Int32`, `Int64`, `Text`, `Bytes`, `Bits`, `ObjectIdentifier`, `Time` | The value, typed. The wrong one throws `InvalidOperationException`: `customer is UTF8String, not BOOLEAN.` `Int32` and `Int64` throw `Asn1ParseException` when the INTEGER in the data doesn't fit them. |
| `NamedValue`, `NamedBits` | The name of an INTEGER or ENUMERATED value; the names of the bits set in a BIT STRING. |
| `Fields`, `this[name]` | SEQUENCE and SET components; `this[name]` is `null` for a name that doesn't exist. |
| `Items` | SEQUENCE OF and SET OF elements. |
| `Choice`, `Chosen` | The name of the chosen CHOICE alternative and its element. |
| `IsDefault` | `true` for an absent component given with its DEFAULT value. |
| `DefinedValue` | The value decoded with the type found for it: of an ANY DEFINED BY or an open type, and the value inside an OCTET STRING with `CONTAINING` (see below). |
| `UnknownExtensions` | Components of later versions of the type, as nodes. |
| `Get("a.b.c")` | An element by path; `null` if a step is missing. CHOICE alternatives are steps too: `order.Get("payment.cash")`. |

`Text` also works on time types, giving the encoded text (`20600101000000Z`). `ToString()` gives the whole value in a notation close to ASN.1, for logs and debugging; an INTEGER longer than 64 octets is written as its size (`<INTEGER, 300000 bytes>`).

* Tags: explicit and implicit tags of the schema are applied and checked, also through references; untagged CHOICE values are matched by tag. SEQUENCE, SET, SEQUENCE OF and SET OF values must be constructed, also under an implicit tag.
* OPTIONAL and DEFAULT: an absent OPTIONAL component is not in `Fields` (`this[name]` gives `null`); an absent DEFAULT component is given with its default value and `IsDefault`. The value is the one written in the module: a BOOLEAN, a number or a named number, an OBJECT IDENTIFIER, a string, the bits of a BIT STRING (digits or names), the bytes of an OCTET STRING, a REAL (`0`, `3.14`, `1.5E3`, `PLUS-INFINITY`, `{ mantissa 5, base 10, exponent -1 }`), and the values with other values inside: a SEQUENCE or SET (`{ x 1, y 2 }`), a list (`{ 1, 2, 3 }`), a CHOICE (`flag : TRUE`), also given by the name of a value of the module (`origin`). For a REAL and for the values with values inside, the element is read from a node built from the value, so it has `Fields`, `Items`, `Chosen` and `Node` as one in the data; a value equal to it is not written by `Encode`, and is refused by `RequireDer`. A DEFAULT that is not a value of its type gives an element without a value.
* Extensions: components and CHOICE alternatives of later versions are kept (`UnknownExtensions`, a `Chosen` with a null `Choice`) and encoded back.
* ENUMERATED: a value that is not one of the items throws, unless the type is extensible (`...`): then it is kept, with a null `NamedValue`.
* Errors name the path of the value, e.g. `Order: component customer ([1] IMPLICIT UTF8String) is missing (offset 0).`

**Strict rules.** With `RequireDer`/`RequireCer`, the rules that need the schema are checked too: contents of implicitly tagged values, DEFAULT values not encoded, named-bit BIT STRINGs without trailing zero bits (unless a SIZE constraint applies), SET components in tag order and SET OF components in encoding order, also under implicit tags (e.g. CMS `signedAttrs`). An INTEGER must also be within its value range: `INTEGER (1..1000)` rejects 5000 with `the INTEGER is out of the range (1..1000)`. Only single ranges are interpreted, with numbers, `MIN`, `MAX` or INTEGER value references as bounds, at the position and through references; extensible ranges (`(1..10, ...)`), unions and the other constraints are not.

```csharp
// S ::= SEQUENCE { a INTEGER, b BOOLEAN DEFAULT FALSE }, AUTOMATIC TAGS, with b written as FALSE.
schema.Decode([0x30, 0x06, 0x80, 0x01, 0x01, 0x81, 0x01, 0x00], "S", DecodeOptions.RequireDer);
// Asn1ParseException: S.b: Not valid DER: a value equal to the DEFAULT must not be encoded (11.5) (offset 5).
```

**Constraints.** `DecodeOptions.CheckConstraints` checks the values against the constraints of their types, with or without a strict option:

```csharp
// Key ::= OCTET STRING (SIZE (16)), given 2 octets.
schema.Decode(data, "Key", DecodeOptions.CheckConstraints);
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
* Generated classes take the option too: `Order.Decode(data, DecodeOptions.CheckConstraints)`. Without a schema (`Decoder.Decode`) it has no effect.
* When encoding, the same check is asked with a fourth argument: `schema.Encode("Order", value, EncodingRules.Der, checkConstraints: true)` throws `ArgumentException` for a value its constraints don't allow.

**REAL.** `Real` reads a REAL as a `double`: `element["weight"]!.Real` (`Value` is the node of the REAL). With `RequireDer` or `RequireCer` its encoding must be the canonical one: base 2, an odd mantissa, the exponent in the fewest octets.

**DATE, TIME-OF-DAY, DATE-TIME.** Their value is the text (`Text`); `Time` reads a DATE (at midnight) and a DATE-TIME as a `DateTimeOffset` with offset 0, and `TimeOfDay` a TIME-OF-DAY as a `TimeSpan`. The digits are read with or without the separators of the value notation (`1985-11-06` or `19851106`). To encode them, give the text. DURATION is text only.

**ANY DEFINED BY.** Without more information, an ANY value stays a node (`Value` is a `Node`). Pass `definedBy`, a table from the value of the identifying component (an OBJECT IDENTIFIER, or an INTEGER as text) to a type, to decode it:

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

**Types found in the object sets.** Modules written with information objects (as those of RFC 5912) say themselves which type goes with which identifier: no table is needed. The value of an open type with a table constraint is decoded with the type the object set gives for the identifying component, and so is the value inside an `OCTET STRING (CONTAINING ...)`:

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

`Value` (and `Bytes`) is what it was: the node of an open type, the bytes of an OCTET STRING. `DefinedValue` is the value read with the type found, or null when there is none: an identifier the set doesn't have, an object without that type. The same holds for `values SET OF ATTRIBUTE.&Type({Set}{@type})` (each item has its `DefinedValue`), for a contents constraint with a plain type (`OCTET STRING (CONTAINING BasicConstraints)`, also on a BIT STRING of whole octets), and inside parameterized types (`Extensions{{CertExtensions}}`). A `definedBy` table given to `Decode` is asked first, also for open types.

`FromJson` and `FromXml` read these values back: the type is found the same way, from the identifying component, wherever it is in the text. Where a value is expected, the hexadecimal digits of an encoding are still read (in JSON, when the type has no values that are strings: there a string is the value).

A value that is not of the type found doesn't stop decoding: `DefinedValue` stays null. With `DecodeOptions.CheckConstraints` it is an error, as is an identifier that is not in an object set without `...`. Contents constraints inside one another are followed for 16 levels.

**With the dynamic keyword.** `AsDynamic()` gives the same value for C# `dynamic`: components are read as members, and give plain values instead of elements.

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

**A real example: an X.509 certificate**, with the RFC 5280 modules:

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

Values of open types (information object fields: see "Types found in the object sets" below), of types from modules not given, of EXTERNAL and EMBEDDED PDV are kept as nodes. The other constraints are checked with `DecodeOptions.CheckConstraints` (below), and when encoding only if asked. The character sets of PrintableString, IA5String and the like are checked only with `RequireDer`/`RequireCer` ([chapter 6](Strict-DER-and-CER)), also under implicit tags. An OPTIONAL ANY or open type followed by other components takes the next value, whatever its tag.

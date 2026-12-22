*Names are written as in C#. In JavaScript, TypeScript and Dart they are the same with a small initial; in Go they are those of the package `miniber`, and what can fail returns an `error`. What differs is said where it does: see [JavaScript and TypeScript](JavaScript-and-TypeScript), [Go](Go) and [Dart](Dart).*

`Asn1Schema.Encode` writes a value of a type from plain values, with the tags, the order and the rules of the schema:

**C#**

```csharp
byte[] der = shop.Encode("Order", new Dictionary<string, object?>
{
    ["id"] = 42,
    ["customer"] = "Mario Rossi",
    ["status"] = "shipped",                           // or 1
    ["items"] = new[]
    {
        new Dictionary<string, object?> { ["code"] = "A-100", ["quantity"] = 2 },
        new Dictionary<string, object?> { ["code"] = "B-200", ["quantity"] = 1 },
    },
    ["payment"] = new Asn1Choice("cash", Asn1Null.Value),
    // express is left out: absent, so FALSE, its DEFAULT
});
// 30 31 80 01 2A 81 0B 4D 61 72 69 6F 20 52 6F 73 73 69 83 01 01 A4 18 30 0A 80 05 41 2D 31 30 30 81 01 02 30 0A ...
```

**JavaScript / TypeScript**

```ts
const der = shop.encode("Order", {
    id: 42,
    customer: "Mario Rossi",
    status: "shipped",                                // or 1
    items: [
        { code: "A-100", quantity: 2 },
        { code: "B-200", quantity: 1 },
    ],
    payment: new Asn1Choice("cash", null),            // or { cash: null }
    // express is left out: absent, so FALSE, its DEFAULT
});
// 30 31 80 01 2A 81 0B 4D 61 72 69 6F 20 52 6F 73 73 69 83 01 01 A4 18 30 0A 80 05 41 2D 31 30 30 81 01 02 30 0A ...
```

**Go**

```go
der, err := shop.Encode("Order", map[string]any{
    "id":       42,
    "customer": "Mario Rossi",
    "status":   "shipped", // or 1
    "items": []any{
        map[string]any{"code": "A-100", "quantity": 2},
        map[string]any{"code": "B-200", "quantity": 1},
    },
    "payment": &miniber.Choice{Alternative: "cash"},
    // express is left out: absent, so FALSE, its DEFAULT
}, miniber.DER)
// 30 31 80 01 2A 81 0B 4D 61 72 69 6F 20 52 6F 73 73 69 83 01 01 A4 18 30 0A 80 05 41 2D 31 30 30 81 01 02 30 0A ...
```

**Dart**

```dart
final der = shop.encode('Order', {
  'id': 42,
  'customer': 'Mario Rossi',
  'status': 'shipped',                 // or 1
  'items': [
    {'code': 'A-100', 'quantity': 2},
    {'code': 'B-200', 'quantity': 1},
  ],
  'payment': Asn1Choice('cash', null), // or {'cash': null}
  // express is left out: absent, so FALSE, its DEFAULT
});
// 30 31 80 01 2A 81 0B 4D 61 72 69 6F 20 52 6F 73 73 69 83 01 01 A4 18 30 0A 80 05 41 2D 31 30 30 81 01 02 30 0A ...
```

| ASN.1 type | C# | JavaScript / TypeScript | Go | Dart |
|------------|----|-------------------------| --- | --- |
| SEQUENCE, SET | `IDictionary<string, object?>` of component names (or `Asn1Fields`, below) | An object or a `Map` of component names (or `Asn1Fields`, below) | `map[string]any` of component names | `Map<String, Object?>` of component names (or `Asn1Fields`, below) |
| SEQUENCE OF, SET OF | Any `IEnumerable` of the element values | An array, or any iterable | A slice | A `List`, or any `Iterable` |
| CHOICE | `new Asn1Choice("alternative", value)` | `new Asn1Choice("alternative", value)`, or an object with that one member: `{ cash: null }` | `&miniber.Choice{Alternative: "alternative", Value: value}` | `Asn1Choice("alternative", value)`, or a map with that one entry: `{"cash": null}` |
| BOOLEAN | `bool` | `boolean` | `bool` | `bool` |
| INTEGER, ENUMERATED | Any integer type or `BigInteger`; or the name of a named number (`"shipped"`) | A `bigint`, or a `number` that is a safe integer; or the name | Any integer type or `*big.Int`; or the name of a named number | An `int` that is exact on the web too (53 bits) or a `BigInt`; or the name of a named number |
| NULL | `Asn1Null.Value` | `null` | `nil` | `null` |
| BIT STRING | `BitString`, `byte[]`; with named bits, also the names of the bits set (`new[] { "read", "exec" }`) | `BitString`, `Uint8Array`; with named bits, also an array of the names | `miniber.BitString`; with named bits, also the names of the bits set, as a `[]string` | `BitString`, `Uint8List`; with named bits, also a list of the names of the bits set |
| OCTET STRING | `byte[]`; with `CONTAINING`, also the value of the type inside it (encoded with DER) | `Uint8Array`; with `CONTAINING`, also the value | `[]byte` | `Uint8List`; with `CONTAINING`, also the value |
| OBJECT IDENTIFIER, RELATIVE-OID, character strings | `string` | `string` | `string` | `String` |
| UTCTime, GeneralizedTime | `DateTimeOffset`, or `DateTime` (taken as UTC if its `Kind` is unspecified) | `Asn1Time`, or `Date` | `time.Time` | `Asn1Time`, or `DateTime` |
| REAL | `double`, `float`, `decimal`, `int`, `long`; or a `Node` | `number`; or a `Node` | `float64` | `double`, `int`; or a `Node` |
| ANY, open types, EXTERNAL... | A `Node`, or the encoded bytes; for an open type whose type an object set gives, also a value of that type | The same | A `*miniber.Node`, or the encoded bytes | A `Node`, or the encoded bytes; for an open type whose type an object set gives, also a value of that type |
| Any type | An `Asn1Element` decoded before | The same | A `*miniber.Element` decoded before | An `Asn1Element` decoded before |
| Any type | A value read with `AsDynamic()` | A value read with `Asn1Codec` | What `Codec.Value` gives for a value of a generated type | What `toValue()` gives for an object of a generated class |

Absent OPTIONAL components are left out of the dictionary (or given as `null`; JavaScript: also `undefined`). DEFAULT components can be left out too; a value equal to the DEFAULT is not written (X.690 11.5). For a BIT STRING without named bits, trailing zero bits are part of the value: `'1010'B` is not the DEFAULT `'101'B`. A BIT STRING with named bits is always written without trailing zero bits (11.2.2), whether it is given as bit names, a `BitString` or `byte[]`: `new[] { "read", "exec" }` and `new BitString([0xA0], 0)` both give `03 02 05 A0`. With a SIZE constraint the bits are written as given, because the constraint can require trailing zeros. A missing required component, an unknown named number or an invalid value throw `ArgumentException` (JavaScript: `RangeError`; Dart: `ArgumentError`), naming the path: `Order: component customer is missing.`

In Go the rules are always given, as the third argument, and JSON and XML are written from an element: `shop.ElementOf("Item", value)` gives the element of a value. `Encode` also takes an `Asn1Type`, a third argument for the rules (`shop.Encode("Item", value, EncodingRules.Cer)`) and a fourth to check the constraints of the schema before encoding (`checkConstraints: true`, [chapter 12](Decoding-with-a-schema)). In Dart the rules and the check are named arguments: `shop.encode("Item", value, rules: EncodingRules.cer, checkConstraints: true)`.

**Names of the keys.** Keys that are not ASN.1 names are matched without hyphens, underscores and case: `ship_to`, `shipTo` and `ShipTo` are `ship-to`. A key that matches no component throws.

**From dynamic values (C#).** A SEQUENCE or SET can also be an `ExpandoObject` (it is a dictionary of its members), so a value can be built with `dynamic`, and values read with `AsDynamic()` can be put in it:

**C#**

```csharp
dynamic item = new ExpandoObject();
item.code = "A-100";
item.quantity = 2;

dynamic order = new ExpandoObject();
order.id = 42;
order.customer = "Mario Rossi";
order.status = "shipped";
order.items = new List<object> { item };

byte[] der = shop.Encode("Order", (object)order);
```

A CHOICE can be a dictionary or an `ExpandoObject` with one member, the alternative. Anonymous types (`new { id = 42 }`) are not accepted: reading them needs reflection.

**JSON.** `ToJson` writes a value with the JSON Encoding Rules (JER, X.697), and `FromJson` reads it back: a way to show ASN.1 values, to store them as text, or to exchange them with systems that speak JSON. In Dart `toJson` and `toXml` take a type and a value, as `encode` does, and a decoded element is written with `elementToJson` and `elementToXml`.

**C#**

```csharp
Asn1Element order = shop.Decode(der, "Order");

string json = shop.ToJson(order);
// {"id":42,"customer":"Mario Rossi","status":"shipped","items":[{"code":"A-100","quantity":2},{"code":"B-200","quantity":1}],"payment":{"cash":null}}

Asn1Element back = shop.FromJson(json, "Order");
byte[] again = shop.Encode(back);                       // the same bytes as der

string fromValues = shop.ToJson("Item", new Dictionary<string, object?> { ["code"] = "C-1", ["quantity"] = 3 }, indented: true);
```

**JavaScript / TypeScript**

```ts
const order = shop.decode(der, "Order");

const json = shop.toJson(order);
// {"id":42,"customer":"Mario Rossi","status":"shipped","items":[{"code":"A-100","quantity":2},{"code":"B-200","quantity":1}],"payment":{"cash":null}}

const back = shop.fromJson(json, "Order");
const again = shop.encodeElement(back);                 // the same bytes as der

const fromValues = shop.toJson("Item", { code: "C-1", quantity: 3 }, true);   // true: with line breaks and indentation
```

**Go**

```go
order, err := shop.Decode(der, "Order", 0)

json, err := shop.ToJSON(order, false)
// {"id":42,"customer":"Mario Rossi","status":"shipped","items":[{"code":"A-100","quantity":2},{"code":"B-200","quantity":1}],"payment":{"cash":null}}

back, err := shop.FromJSON(json, "Order", 0)
again, err := shop.EncodeElement(back, miniber.DER) // the same bytes as der

item, err := shop.ElementOf("Item", map[string]any{"code": "C-1", "quantity": 3})
fromValues, err := shop.ToJSON(item, true) // true: with line breaks and indentation
```

**Dart**

```dart
final order = shop.decode(der, 'Order');

final json = shop.elementToJson(order);
// {"id":42,"customer":"Mario Rossi","status":"shipped","items":[{"code":"A-100","quantity":2},{"code":"B-200","quantity":1}],"payment":{"cash":null}}

final back = shop.fromJson(json, 'Order');
final again = shop.encodeElement(back); // the same bytes as der

final fromValues = shop.toJson('Item', {'code': 'C-1', 'quantity': 3}, indented: true); // with line breaks and indentation
```

| ASN.1 | JSON |
|-------|------|
| SEQUENCE, SET | An object; absent components, and those with their DEFAULT value, are left out |
| SEQUENCE OF, SET OF | An array |
| CHOICE | An object with one member, the alternative: `{"cash":null}` |
| BOOLEAN, NULL | `true`, `false`, `null` |
| INTEGER | A number, of any size |
| REAL | A number, with the shortest digits that give it back (the same on every framework); `"INF"`, `"-INF"`, `"NaN"` and `"-0"` for the special values |
| ENUMERATED | The name of the item: `"shipped"` (the number, for an item of a later version) |
| OBJECT IDENTIFIER, character strings, time types | A string: `"1.2.840.113549"`, `"20261130100000Z"` |
| OCTET STRING | Hexadecimal digits: `"01AB"`; with `CONTAINING`, the value inside it, when it is one of the type |
| BIT STRING | With a size fixed by a constraint, hexadecimal digits; otherwise `{"value":"A0","length":3}` |
| ANY, open types | The value, if a type was found for it (a `definedBy` table, or an object set of the schema); otherwise the hexadecimal digits of its BER encoding |

* `FromJson(json, type, DecodeOptions.CheckConstraints)` also checks the constraints of the schema.
* Text that is not JSON, or not a value of the type, throws `Asn1ParseException`, with the path and the position: `Item.quantity: an integer expected, found a string (position 27).` Nesting is limited to 64 levels.
* A value without its type has no JSON form in X.697: the hexadecimal BER encoding used for it here is this library's own choice, read back by `FromJson`. Components of a later version of an extensible type are left out of the JSON, and skipped when reading.
* The JSON reader and writer are part of the library: no dependency, and nothing that Native AOT or trimming can't handle. Numbers keep their size, in JavaScript too.

**XML.** `ToXml` and `FromXml` do the same with the basic XML Encoding Rules (BASIC-XER, X.693):

**C#**

```csharp
string xml = shop.ToXml(order);
// <Order><id>42</id><customer>Mario Rossi</customer><status><shipped/></status><items><Item><code>A-100</code><quantity>2</quantity></Item>...</items><payment><cash/></payment></Order>

Asn1Element back = shop.FromXml(xml, "Order");
```

**JavaScript / TypeScript**

```ts
const xml = shop.toXml(order);
// <Order><id>42</id><customer>Mario Rossi</customer><status><shipped/></status><items><Item><code>A-100</code><quantity>2</quantity></Item>...</items><payment><cash/></payment></Order>

const back = shop.fromXml(xml, "Order");
```

**Go**

```go
xml, err := shop.ToXML(order, false)
// <Order><id>42</id><customer>Mario Rossi</customer><status><shipped/></status><items><Item><code>A-100</code><quantity>2</quantity></Item>...</items><payment><cash/></payment></Order>

back, err := shop.FromXML(xml, "Order", 0)
```

**Dart**

```dart
final xml = shop.elementToXml(order);
// <Order><id>42</id><customer>Mario Rossi</customer><status><shipped/></status><items><Item><code>A-100</code><quantity>2</quantity></Item>...</items><payment><cash/></payment></Order>

final back = shop.fromXml(xml, 'Order');
```

| ASN.1 | XML |
|-------|-----|
| The value itself | An element named after its type: `<Order>` |
| SEQUENCE, SET | An element per component, named after it; absent components, and those with their DEFAULT value, are left out |
| SEQUENCE OF, SET OF | An element per item, named after its type (`<Item>`, `<INTEGER>`) or after the identifier written before the type |
| CHOICE | The element of the alternative: `<payment><cash/></payment>` |
| BOOLEAN, ENUMERATED | An empty element: `<true/>`, `<shipped/>` |
| NULL | An element without contents: `<note/>` |
| INTEGER | A number; a named number, an empty element with its name: `<high/>` |
| REAL | A number, with the shortest digits that give it back; `<PLUS-INFINITY/>`, `<MINUS-INFINITY/>`, `<NOT-A-NUMBER/>` |
| BIT STRING, OCTET STRING | Binary digits (`101`), hexadecimal digits (`01AB`); an OCTET STRING with `CONTAINING`, the value inside it as an element named after its type |
| OBJECT IDENTIFIER, character strings, time types | Text |
| ANY, open types | As for JSON: the value, as an element named after its type, or the hexadecimal digits of its BER encoding |

* In a SEQUENCE OF or SET OF, a BOOLEAN, an ENUMERATED, a NULL and a CHOICE are not wrapped in an element of their type, because their value already is one: `<flags><true/><false/></flags>`.
* `FromXml` also reads the forms other encoders write: `true` and `false` as text, an ENUMERATED item as text, a named number as its number, named bits as empty elements. Components can come in any order; comments and processing instructions are skipped; a DTD is refused.
* Invalid XML, or XML that is not a value of the type, throws `Asn1ParseException` with the path and the line. The checks of `FromJson` apply: `CheckConstraints`, 64 levels of nesting.
* Only BASIC-XER: the encoding instructions of EXTENDED-XER are not supported. Strings can't hold the characters XML 1.0 can't (most control characters): `ToXml` throws `ArgumentException` (JavaScript: `RangeError`; Dart: `ArgumentError`) for them.

**Changing a decoded value.** Elements are read-only. Give `Encode` a dictionary that mixes decoded elements and new values:

**C#**

```csharp
Asn1Element order = shop.Decode(der, "Order");

byte[] changed = shop.Encode("Order", new Dictionary<string, object?>
{
    ["id"] = order["id"],
    ["customer"] = "Anna Bianchi",                    // the new value
    ["status"] = order["status"],
    ["items"] = order["items"],
});

byte[] same = shop.Encode(order);                    // a decoded element, encoded again
```

**JavaScript / TypeScript**

```ts
const order = shop.decode(der, "Order");

const changed = shop.encode("Order", {
    id: order.field("id"),
    customer: "Anna Bianchi",                         // the new value
    status: order.field("status"),
    items: order.field("items"),
});

const same = shop.encodeElement(order);               // a decoded element, encoded again
```

**Go**

```go
order, err := shop.Decode(der, "Order", 0)

changed, err := shop.Encode("Order", map[string]any{
    "id":       order.Field("id"),
    "customer": "Anna Bianchi", // the new value
    "status":   order.Field("status"),
    "items":    order.Field("items"),
}, miniber.DER)

unchanged, err := shop.EncodeElement(order, miniber.DER) // a decoded element, encoded again
```

**Dart**

```dart
final order = shop.decode(der, 'Order');

final changed = shop.encode('Order', {
  'id': order.field('id'),
  'customer': 'Anna Bianchi', // the new value
  'status': order.field('status'),
  'items': order.field('items'),
});

final same = shop.encodeElement(order); // a decoded element, encoded again
```

`Encode(element)` (JavaScript and Dart: `encodeElement(element)`) builds the encoding from the values, so it is canonical for the rules: a DEFAULT value written out in BER doesn't come back. For a byte-for-byte copy of BER data, use `Encoder.Encode(element.Node, EncodingRules.Ber)`.

**Keeping extensions.** An extensible type (`...`) decoded with an older version of the schema keeps the newer components in `UnknownExtensions`. `Encode(element)` writes them back; to write them with changed values, use `Asn1Fields`, a dictionary (JavaScript and Dart: a `Map`) that carries them:

**C#**

```csharp
Asn1Element old = shop.Decode(dataFromANewerVersion, "Order"); // old.UnknownExtensions: the unknown "note" component

var fields = new Asn1Fields
{
    ["id"] = 8,
    ["customer"] = old["customer"],
    ["status"] = old["status"],
    ["items"] = old["items"],
};
fields.UnknownExtensions.AddRange(old.UnknownExtensions); // written after the known components

byte[] updated = shop.Encode("Order", fields);           // the newer version still reads its "note"
```

**JavaScript / TypeScript**

```ts
const old = shop.decode(dataFromANewerVersion, "Order"); // old.unknownExtensions: the unknown "note" component

const fields = new Asn1Fields([
    ["id", 8],
    ["customer", old.field("customer")],
    ["status", old.field("status")],
    ["items", old.field("items")],
]);
fields.unknownExtensions.push(...old.unknownExtensions); // written after the known components

const updated = shop.encode("Order", fields);            // the newer version still reads its "note"
```

**Dart**

```dart
final old = shop.decode(dataFromANewerVersion, 'Order'); // old.unknownExtensions: the unknown "note" component

final fields = Asn1Fields({
  'id': 8,
  'customer': old.field('customer'),
  'status': old.field('status'),
  'items': old.field('items'),
});
fields.unknownExtensions.addAll(old.unknownExtensions);  // written after the known components

final updated = shop.encode('Order', fields);            // the newer version still reads its "note"
```

In Go a map has no place for the components that are not known. A decoded element given as it is keeps them, and so do the generated types, in their `UnknownExtensions` field ([chapter 14](Generated-code)).

**Nodes from values.** `ToNode(type, value)` builds the node instead of the bytes (in JavaScript and in Dart the type can also be given by name), to nest it in nodes built by hand:

**C#**

```csharp
Node item = shop.ToNode(shop.GetType("Item"), new Dictionary<string, object?> { ["code"] = "C-1", ["quantity"] = 3 });
byte[] both = Encoder.Encode(Node.Sequence(item, Node.Null())); // 30 0C 30 08 80 03 43 2D 31 81 01 03 05 00
```

**JavaScript / TypeScript**

```ts
const item = shop.toNode("Item", { code: "C-1", quantity: 3 });
const both = encode(Node.sequence(item, Node.null())); // 30 0C 30 08 80 03 43 2D 31 81 01 03 05 00
```

**Go**

```go
itemNode, err := shop.ToNode("Item", map[string]any{"code": "C-1", "quantity": 3})
both, err := miniber.NewSequence(itemNode, miniber.NewNull()).Encode(miniber.DER) // 30 0C 30 08 80 03 43 2D 31 81 01 03 05 00
```

**Dart**

```dart
final item = shop.toNode('Item', {'code': 'C-1', 'quantity': 3});
final both = Node.sequence([item, Node.asn1Null()]).encode(); // 30 0C 30 08 80 03 43 2D 31 81 01 03 05 00
```

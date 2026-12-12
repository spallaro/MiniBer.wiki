`Asn1Schema.Encode` writes a value of a type from plain .NET values, with the tags, the order and the rules of the schema:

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

| ASN.1 type | .NET value |
|------------|------------|
| SEQUENCE, SET | `IDictionary<string, object?>` of component names (or `Asn1Fields`, below) |
| SEQUENCE OF, SET OF | Any `IEnumerable` of the element values |
| CHOICE | `new Asn1Choice("alternative", value)` |
| BOOLEAN | `bool` |
| INTEGER, ENUMERATED | Any integer type or `BigInteger`; or the name of a named number (`"shipped"`) |
| NULL | `Asn1Null.Value` |
| BIT STRING | `BitString`, `byte[]`; with named bits, also the names of the bits set (`new[] { "read", "exec" }`) |
| OCTET STRING | `byte[]`; with `CONTAINING`, also the value of the type inside it (encoded with DER) |
| OBJECT IDENTIFIER, RELATIVE-OID, character strings | `string` |
| UTCTime, GeneralizedTime | `DateTimeOffset`, or `DateTime` (taken as UTC if its `Kind` is unspecified) |
| REAL | `double`, `float`, `decimal`, `int`, `long`; or a `Node` |
| ANY, open types, EXTERNAL... | A `Node`, or the encoded bytes; for an open type whose type an object set gives, also a value of that type |
| Any type | A value read with `AsDynamic()` |
| Any type | An `Asn1Element` decoded before |

Absent OPTIONAL components are left out of the dictionary (or given as `null`). DEFAULT components can be left out too; a value equal to the DEFAULT is not written (X.690 11.5). For a BIT STRING without named bits, trailing zero bits are part of the value: `'1010'B` is not the DEFAULT `'101'B`. A BIT STRING with named bits is always written without trailing zero bits (11.2.2), whether it is given as bit names, a `BitString` or `byte[]`: `new[] { "read", "exec" }` and `new BitString([0xA0], 0)` both give `03 02 05 A0`. With a SIZE constraint the bits are written as given, because the constraint can require trailing zeros. A missing required component, an unknown named number or an invalid value throw `ArgumentException`, naming the path: `Order: component customer is missing.`

`Encode` also takes an `Asn1Type`, a third argument for the rules (`shop.Encode("Item", value, EncodingRules.Cer)`) and a fourth to check the constraints of the schema before encoding (`checkConstraints: true`, [chapter 12](Decoding-with-a-schema)).

**From dynamic values.** A SEQUENCE or SET can also be an `ExpandoObject` (it is a dictionary of its members), so a value can be built with `dynamic`, and values read with `AsDynamic()` can be put in it:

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

Keys that are not ASN.1 names are matched as in [chapter 12](Decoding-with-a-schema): `ship_to`, `shipTo` and `ShipTo` are `ship-to`; a key that matches no component throws `ArgumentException`. A CHOICE can be a dictionary or an `ExpandoObject` with one member, the alternative. Anonymous types (`new { id = 42 }`) are not accepted: reading them needs reflection.

**JSON.** `ToJson` writes a value with the JSON Encoding Rules (JER, X.697), and `FromJson` reads it back: a way to show ASN.1 values, to store them as text, or to exchange them with systems that speak JSON.

```csharp
Asn1Element order = shop.Decode(der, "Order");

string json = shop.ToJson(order);
// {"id":42,"customer":"Mario Rossi","status":"shipped","items":[{"code":"A-100","quantity":2},{"code":"B-200","quantity":1}],"payment":{"cash":null}}

Asn1Element back = shop.FromJson(json, "Order");
byte[] again = shop.Encode(back);                       // the same bytes as der

string fromValues = shop.ToJson("Item", new Dictionary<string, object?> { ["code"] = "C-1", ["quantity"] = 3 }, indented: true);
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
* The JSON reader and writer are part of the library: no dependency, and nothing that Native AOT or trimming can't handle.

**XML.** `ToXml` and `FromXml` do the same with the basic XML Encoding Rules (BASIC-XER, X.693):

```csharp
string xml = shop.ToXml(order);
// <Order><id>42</id><customer>Mario Rossi</customer><status><shipped/></status><items><Item><code>A-100</code><quantity>2</quantity></Item>...</items><payment><cash/></payment></Order>

Asn1Element back = shop.FromXml(xml, "Order");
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
* Only BASIC-XER: the encoding instructions of EXTENDED-XER are not supported. Strings can't hold the characters XML 1.0 can't (most control characters): `ToXml` throws `ArgumentException` for them.

**Changing a decoded value.** Elements are read-only. Give `Encode` a dictionary that mixes decoded elements and new values:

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

`Encode(element)` builds the encoding from the values, so it is canonical for the rules: a DEFAULT value written out in BER doesn't come back. For a byte-for-byte copy of BER data, use `Encoder.Encode(element.Node, EncodingRules.Ber)`.

**Keeping extensions.** An extensible type (`...`) decoded with an older version of the schema keeps the newer components in `UnknownExtensions`. `Encode(element)` writes them back; to write them with changed values, use `Asn1Fields`, a dictionary that carries them:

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

**Nodes from values.** `ToNode(type, value)` builds the node instead of the bytes, to nest it in nodes built by hand:

```csharp
Node item = shop.ToNode(shop.GetType("Item"), new Dictionary<string, object?> { ["code"] = "C-1", ["quantity"] = 3 });
byte[] both = Encoder.Encode(Node.Sequence(item, Node.Null())); // 30 0C 30 08 80 03 43 2D 31 81 01 03 05 00
```

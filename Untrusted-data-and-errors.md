*Names are written as in C#. In JavaScript, TypeScript and Dart they are the same with a small initial; in Go they are those of the package `miniber`, and what can fail returns an `error`. What differs is said where it does: see [JavaScript and TypeScript](JavaScript-and-TypeScript), [Go](Go) and [Dart](Dart).*

The decoder is meant for data from the outside: lengths are checked against the data before anything is allocated, and nesting is limited.

* Nesting: at most `Decoder.DefaultMaxDepth` levels (64); deeper data throws `Asn1ParseException: Maximum nesting depth (64) exceeded`. `Decode(data, options, maxDepth)` changes the limit (JavaScript: `decode(data, { maxDepth })`). The encoder has its own limit, `Encoder.MaxDepth` (1024; JavaScript: `maxEncodingDepth`), for nodes built in code.
* Lengths: a length beyond the end of the data throws `UnexpectedEndOfStreamException`, without allocating it.
* ASN.1 module text: types and values can be nested up to 100 levels; deeper text throws `Asn1SchemaException` instead of exhausting the stack. So does a value that refers to a value that refers to a value, for more than 100 levels.
* Memory: in .NET a decoded node takes about 72 bytes, whatever its size (a little more for one that has inner nodes), so data made only of empty values (2 bytes each) takes about 40 times its size once decoded; in JavaScript the size of a node depends on the engine, and the proportion is of the same kind. By default the number of nodes is not limited (`Decoder.NoNodeLimit`): for data from the outside, limit its size, or pass `maxNodes` to `Decode(data, options, maxDepth, maxNodes)` (JavaScript: `decode(data, { maxNodes })`). More nodes throw `Asn1ParseException: Maximum number of nodes (1000) exceeded`. `Asn1Schema.Decode` takes the same limits. The decoder copies the data once (not at all with `DecodeOptions.NoCopy`, [chapter 2](Decoding)), and every node refers to that copy: keeping one node keeps all of it.
* Messages: text taken from the data (an invalid time value, for instance) is cut to 40 characters and to printable ASCII before it goes into an exception message.
* Readers check sizes before building values: `ReadInt32()`/`ReadInt64()` reject too many octets without converting them, and an OBJECT IDENTIFIER subidentifier longer than `Node.MaxOidSubidentifierOctets` (64 octets) throws.

In Go the limits are fields of a `miniber.Decoder`: `miniber.Decoder{MaxDepth: 16, MaxNodes: 10_000}.Decode(data)`. The constants are `miniber.DefaultMaxDepth`, `NoNodeLimit`, `MaxEncodingDepth` and `MaxOIDSubidentifierOctets`.

In Dart the limits are named arguments: `decode(data, maxDepth: 16, maxNodes: 10000)`. The constants are `defaultMaxDepth`, `noNodeLimit`, `maxEncodingDepth` and `Node.maxOidSubidentifierOctets`.

Exceptions, and in Go the errors that are returned:

| C# | JavaScript / TypeScript | Go | Dart | When |
|----|-------------------------| --- | --- |------|
| `Asn1ParseException` | `Asn1ParseError` | `*miniber.ParseError` | `Asn1ParseException`, which is a `FormatException` | Invalid data: decoding, reading values, strict rules, schema decoding, JSON and XML that are not valid. The message ends with the offset in the data. |
| `UnexpectedEndOfStreamException` | `UnexpectedEndOfStreamError` | `miniber.ErrUnexpectedEnd`, a `*ParseError`: `errors.Is(err, miniber.ErrUnexpectedEnd)` | `UnexpectedEndOfStreamException` | Data ends before a value does (derives from the one above, so catching that is enough). |
| `Asn1SchemaException` | `Asn1SchemaError` | `*miniber.SchemaError` | `Asn1SchemaException` | Invalid ASN.1 module text, with `ModuleName`, `Line` and `Column` ([chapter 11](ASN.1-modules)). |
| `ArgumentException` | `RangeError` | `*miniber.ValueError` | `ArgumentError` | Invalid values given to the library: a character not allowed in a PrintableString, a missing component or an unknown named number when encoding with a schema, `RequireDer \| RequireCer`. |
| `InvalidOperationException` | `TypeError` | `*miniber.ValueError` | `StateError` | An `Asn1Element` read as the wrong type, e.g. `Boolean` on a string ([chapter 12](Decoding-with-a-schema)). In C# also a node with a negative `TagNumber` given to the encoder; in JavaScript a `Tag` can't be made with one (`RangeError`). |

The messages about the data and about the modules are the same in the four libraries, word for word. Those for XML that is not well formed are not: in .NET they come from the XML reader of the framework.

**C#**

```csharp
try
{
    Nodes nodes = Decoder.Decode(input, DecodeOptions.RequireDer);
}
catch (Asn1ParseException e) // UnexpectedEndOfStreamException included
{
    Console.WriteLine($"Rejected: {e.Message}");
}
```

**JavaScript / TypeScript**

```ts
try {
    const nodes = decode(input, DecodeOptions.RequireDer);
} catch (e) {
    if (!(e instanceof Asn1ParseError)) throw e;   // UnexpectedEndOfStreamError is one too
    console.log(`Rejected: ${e.message}`);
}
```

**Go**

```go
nodes, err := miniber.Decode(input, miniber.RequireDER)
var parseError *miniber.ParseError
if errors.As(err, &parseError) { // miniber.ErrUnexpectedEnd is one too
    fmt.Println("Rejected:", err)
}
```

**Dart**

```dart
try {
  final nodes = decode(input, options: DecodeOptions.requireDer);
  print(nodes.length);
} on Asn1ParseException catch (e) { // UnexpectedEndOfStreamException is one too
  print('Rejected: ${e.message}');
}
```

## Other limits

Some limits have fixed values, and are not options:

* With a schema, `maxDepth` and `maxNodes` hold also for the value inside an `OCTET STRING (CONTAINING T)` or `BIT STRING (CONTAINING T)`: its levels go on from the string, and its nodes count with the others.
* JSON and XML: at most 64 levels of nesting and 1,000,000 values (elements, for XML) in one text. An XML text nested deeper is refused as a whole, also where the elements are of a later version and would be passed over.
* An INTEGER or ENUMERATED is written as JSON or XML, and read from them, up to 4096 characters. A larger number is still decoded and encoded: it has no text form.
* An arc of an OBJECT IDENTIFIER takes at most 64 octets (135 digits as text).
* ASN.1 modules: 100 levels of types or values one inside the other, 10,000 components in a type that has `COMPONENTS OF`, 16 levels of parameterized types used one in the other, 1,000,000 objects in all the object sets, 256 components in an OBJECT IDENTIFIER value, 4096 digits in a number, 1,048,575 as the number of a named bit. Modules beyond these throw `Asn1SchemaException`.

## Decoding with `Lazy`

With `DecodeOptions.Lazy` the inner nodes are read, and checked, when they are asked for. So `Decode` with `Lazy` and `RequireDer` succeeds on data whose inner nodes are not DER: the error comes when those nodes are read. Before you trust such data as a whole (to verify a signature over it, to compute a hash of it), read all of it, or decode without `Lazy`.

## What is shared

A node does not copy its contents each time they are asked for: `Contents` gives the same array to every caller (in Go, `Contents()` is a part of the decoded data, and `Element.Fields()` the list of the element itself). Code that writes into them changes what every other reader sees: copy first.

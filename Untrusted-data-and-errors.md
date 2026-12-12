The decoder is meant for data from the outside: lengths are checked against the data before anything is allocated, and nesting is limited.

* Nesting: at most `Decoder.DefaultMaxDepth` levels (64); deeper data throws `Asn1ParseException: Maximum nesting depth (64) exceeded`. `Decode(data, options, maxDepth)` changes the limit. The encoder has its own limit, `Encoder.MaxDepth` (1024), for nodes built in code.
* Lengths: a length beyond the end of the data throws `UnexpectedEndOfStreamException`, without allocating it.
* ASN.1 module text: types and values can be nested up to 100 levels; deeper text throws `Asn1SchemaException` instead of exhausting the stack. So does a value that refers to a value that refers to a value, for more than 100 levels.
* Memory: a decoded node takes about 72 bytes, whatever its size (a little more for one that has inner nodes), so data made only of empty values (2 bytes each) takes about 40 times its size once decoded. By default the number of nodes is not limited (`Decoder.NoNodeLimit`): for data from the outside, limit its size, or pass `maxNodes` to `Decode(data, options, maxDepth, maxNodes)`. More nodes throw `Asn1ParseException: Maximum number of nodes (1000) exceeded`. `Asn1Schema.Decode` has the same overload. The decoder copies the data once (not at all with `DecodeOptions.NoCopy`, [chapter 2](Decoding)), and every node refers to that copy: keeping one node keeps all of it.
* Messages: text taken from the data (an invalid time value, for instance) is cut to 40 characters and to printable ASCII before it goes into an exception message.
* Readers check sizes before building values: `ReadInt32()`/`ReadInt64()` reject too many octets without converting them, and an OBJECT IDENTIFIER subidentifier longer than `Node.MaxOidSubidentifierOctets` (64 octets) throws.

Exceptions:

| Exception | When |
|-----------|------|
| `Asn1ParseException` | Invalid data: decoding, reading values, strict rules, schema decoding. The message ends with the offset in the data. |
| `UnexpectedEndOfStreamException` | Data ends before a value does (derives from `Asn1ParseException`, so catching that is enough). |
| `Asn1SchemaException` | Invalid ASN.1 module text, with `ModuleName`, `Line` and `Column` ([chapter 11](ASN.1-modules)). |
| `ArgumentException` | Invalid values given to the library: a character not allowed in a PrintableString, a missing component or an unknown named number when encoding with a schema, `RequireDer \| RequireCer`. |
| `InvalidOperationException` | An `Asn1Element` read as the wrong type, e.g. `Boolean` on a string ([chapter 12](Decoding-with-a-schema)); a node with a negative `TagNumber` given to the encoder. |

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

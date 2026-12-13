MiniBer for Go is the same library as MiniBer for .NET, written in Go: the nodes, the ASN.1 modules, JSON and XML, and Go types generated from the modules. It is in a repository of its own, [miniber-go](https://github.com/spallaro/miniber-go), with no dependencies beyond the standard library.

```
go get github.com/spallaro/miniber-go/v4
```

```go
import "github.com/spallaro/miniber-go/v4"
```

Everything is in one package, `miniber`. The module has the version number of the NuGet and of the npm package; the `/v4` at the end of its path is the major version, as Go wants it written.

The guide is one for the three libraries. Each chapter gives its examples in Go too, after those in C# and in JavaScript, and says where Go differs. This page says how the names of C# become those of Go, so that the chapters need not repeat it.

## Names

Go has no classes with static members, properties, overloads, exceptions or default arguments, so the same things are written in another way:

* **Functions of the package** for what C# has as static members: `Decoder.Decode` is `miniber.Decode`, `Asn1Schema.Parse` is `miniber.ParseSchema`, `Node.Sequence` is `miniber.NewSequence`.
* **Methods** for the properties of nodes, lists and elements: `node.Tag` is `node.Tag()`, `element.Text` is `element.Text()`.
* **An `error`** as the last result of what can fail, where the other libraries throw: `value, err := node.ReadInt32()`.
* **Names without `Asn1`**, which the name of the package already says: `Asn1Schema` is `miniber.Schema`, `Asn1Element` is `miniber.Element`.
* **Acronyms in capitals**, as Go writes them: `RequireDer` is `RequireDER`, `Utf8String` is `UTF8String`, `ToJson` is `ToJSON`.
* **Every argument given**: the options of `Decode` (`0` for none), the rules of `Encode`, `recursive`, `indented`.

| C# | Go |
|----|----|
| `Decoder.Decode(data)`, `Decoder.Decode(data, options)` | `miniber.Decode(data, 0)`, `miniber.Decode(data, options)` |
| `Decoder.Decode(data, options, maxDepth, maxNodes)` | `miniber.Decoder{Options: options, MaxDepth: n, MaxNodes: m}.Decode(data)` |
| `Decode(data, offset, count, options)` | `miniber.Decode(data[offset:offset+count], options)` |
| `Encoder.Encode(node, rules)`, `Encoder.Encode(nodes, rules)` | `node.Encode(rules)`, `nodes.Encode(rules)`, `miniber.Encode(rules, nodes...)` |
| `DecodeOptions.RequireDer`, `EncodingRules.Der` | `miniber.RequireDER`, `miniber.DER` |
| `Classes.ContextSpecific`, `UniversalTypes.Utf8String`, `ContentTypes.Primitive` | `miniber.ClassContextSpecific`, `miniber.TypeUTF8String`, `miniber.Primitive` |
| `new Tag(tagClass, number)`, `Tag.Context(0)`, `Tag.Integer` | `miniber.Tag{Class: class, Number: number}`, `miniber.ContextTag(0)`, `miniber.TagInteger` |
| `nodes[0]`, `nodes.Count`, `foreach` | `nodes.At(0)`, `nodes.Len()`, `for _, node := range nodes.All()` |
| `Search(tagNumber)`, `Search(identifierOctets)`, `Search(tag)` | `SearchNumber(tagNumber, recursive)`, `SearchIdentifier(identifierOctets, recursive)`, `Search(tag, recursive)` |
| `node.TryParseSubNodes(out Nodes? inner)`, which returns `bool` | `inner, ok := node.TryParseSubNodes(0)` |
| `Node.Create(tag, contents)`, `Node.Create(tag, nodes)` | `miniber.NewNode(tag, contents)`, `miniber.NewConstructed(tag, nodes...)` |
| `Node.Integer(value)` | `miniber.NewInt(value)` for an `int64`, `miniber.NewInteger(value)` for a `*big.Int` |
| `Node.BitString(bytes, unusedBits)`, `Node.RelativeObjectIdentifier(value)` | `miniber.NewBits(bytes, unusedBits)`, `miniber.NewRelativeOID(value)` |
| `ReadString(stringType)`, `ReadRelativeObjectIdentifier()` | `ReadStringAs(stringType)`, `ReadRelativeOID()` |
| `bits[0]`, `bits.Length` (a `BitString`) | `bits.Bit(0)`, `bits.Len()` |
| `ToString()` | `String()` |
| `schema.GetType(name)`, `GetValue`, `GetClass`, `GetObject`, `GetObjectSet`, `GetModule` | `schema.Type(name)`, `Value`, `Class`, `Object`, `ObjectSet`, `Module` |
| `element["name"]` | `element.Field("name")` |
| `element.Int32`, `element.Int64` | `element.Int64()` |
| `schema.Decode(node, type)` | `schema.DecodeNode(node, typeName, options)` |
| `schema.Encode(element)` | `schema.EncodeElement(element, rules)` |
| `schema.Decode(data, type, options, definedBy: table)` | `miniber.SchemaDecoder{Schema: schema, Options: options, DefinedBy: table}.Decode(data, type)` |
| `schema.Encode(type, value, rules, checkConstraints: true)` | `miniber.SchemaEncoder{Schema: schema, Rules: rules, CheckConstraints: true}.Encode(type, value)` |
| `schema.ToJson(type, value)` | `schema.ElementOf(typeName, value)`, then `schema.ToJSON(element, indented)` |
| `object["field"]` (an `Asn1Object`) | `object.Get("field")` |

## Types

| C# | Go |
|----|----|
| `byte[]`, `ReadOnlyMemory<byte>` | `[]byte` |
| `int`, `long`, `double` | `int`, `int32`, `int64`, `float64` |
| `BigInteger` | `*big.Int` |
| `DateTimeOffset`, `DateTime` | `time.Time`, with the offset the value was written with |
| `TimeSpan` (a TIME-OF-DAY) | `time.Duration` |
| `IDictionary<string, object?>` | `map[string]any` |
| `IEnumerable<T>`, `List<T>` | A slice; a list of nodes is an iterator (`All()`, `Descendants()`) or a slice (`Slice()`) |
| `Asn1Null.Value` | `nil` |
| `null` for what is not there | `nil`, also for an index beyond the end of a list; `""` for a name |
| `Asn1ParseException` | `*miniber.ParseError` |
| `UnexpectedEndOfStreamException` | A `*miniber.ParseError` for which `errors.Is(err, miniber.ErrUnexpectedEnd)` is true |
| `Asn1SchemaException` | `*miniber.SchemaError` |
| `ArgumentException`, `ArgumentOutOfRangeException`, `InvalidOperationException` | `*miniber.ValueError` |

The messages of the errors about the data and about the modules are the same, word for word.

**`nil` is safe to read.** The methods of a `*miniber.Nodes` and of a `*miniber.Element`, and the readers of a `*miniber.Node` (`ReadString()` and the others), can be called on `nil`: a list is then empty, and a reader returns an error. So a search that finds nothing can be followed by a reader, with one check at the end: `text, err := nodes.First(miniber.TagUTF8String, true).ReadString()`.

**Nodes that carry an error.** The functions that build a node return the node alone, so that they can be written one inside another. A value that is not valid gives a node that carries its error: `Err()` says it, and `Encode` returns it ([chapter 9](Building-nodes)).

## What only one has

| Only in C# and JavaScript | Only in Go |
|---------------------------|------------|
| `AsDynamic()` and `Asn1Codec`, values without types written for them ([chapter 12](Decoding-with-a-schema)) | `Codec[T]` with structs written by hand, with the tags of the generated ones ([chapter 14](Generated-code)) |
| `Asn1Fields`, a dictionary that also has the components of later versions ([chapter 13](Encoding-with-a-schema)) | `ReadNodes()` and `ReadAll()`, which give the error of inner nodes read late ([chapter 2](Decoding)) |
| `ToJson` and `ToXml` from a value given as for `Encode` | `ElementOf`, the element of such a value |
| `Search(Classes, int)`, the index of a `Nodes` list by identifier octets (C#); `readNumber()`, `Asn1Time` (JavaScript) | `--int64`, which has every INTEGER of the generated types be an `int64` |
| Native AOT and trimming; browsers ([chapter 15](Platforms,-AOT-and-trimming)) | |

Everything else is in the three, and gives the same results: the libraries are tested on the same data ([Building and testing](Building-and-testing)).

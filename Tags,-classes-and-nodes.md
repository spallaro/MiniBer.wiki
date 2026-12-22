*Names are written as in C#. In JavaScript, TypeScript and Dart they are the same with a small initial; in Go they are those of the package `miniber`, and what can fail returns an `error`. What differs is said where it does: see [JavaScript and TypeScript](JavaScript-and-TypeScript), [Go](Go) and [Dart](Dart).*

Every BER value is a TLV: identifier octets (the **tag**: a class, a number, and whether the value is primitive or constructed), length octets, and the contents. A constructed value contains other TLVs.

`Tag` identifies a value by class and number, the way ASN.1 writes it:

**C#**

```csharp
Tag.Context(0)                          // [0]
Tag.Application(1)                      // [APPLICATION 1]
Tag.Private(2)                          // [PRIVATE 2]
Tag.Universal(UniversalTypes.Utf8String) // [UNIVERSAL 12], same as Tag.Utf8String
new Tag(Classes.ContextSpecific, 3)     // [3]
```

**JavaScript / TypeScript**

```ts
Tag.context(0)                            // [0]
Tag.application(1)                        // [APPLICATION 1]
Tag.private(2)                            // [PRIVATE 2]
Tag.universal(UniversalTypes.Utf8String)  // [UNIVERSAL 12], same as Tag.utf8String
new Tag(Classes.ContextSpecific, 3)       // [3]
```

**Go**

```go
miniber.ContextTag(0)                                       // [0]
miniber.ApplicationTag(1)                                   // [APPLICATION 1]
miniber.PrivateTag(2)                                       // [PRIVATE 2]
miniber.UniversalTag(miniber.TypeUTF8String)                // [UNIVERSAL 12], same as miniber.TagUTF8String
miniber.Tag{Class: miniber.ClassContextSpecific, Number: 3} // [3]
```

**Dart**

```dart
Tag.context(0)                           // [0]
Tag.application(1)                       // [APPLICATION 1]
Tag.private(2)                           // [PRIVATE 2]
Tag.universal(UniversalTypes.utf8String) // [UNIVERSAL 12], same as Tag.utf8String
Tag(Classes.contextSpecific, 3)          // [3]
```

`ToString()` gives exactly that notation. Tags are values: `==` compares class and number (JavaScript: `a.equals(b)`), and `Class` and `Number` give them (JavaScript: `tagClass` and `number`). Constants exist for the common universal types: `Tag.Boolean`, `Integer`, `BitString`, `OctetString`, `Null`, `ObjectIdentifier`, `Enumerated`, `Utf8String`, `Sequence`, `Set`, `PrintableString`, `IA5String`, `UtcTime`, `GeneralizedTime`, `BmpString`.

In Go a `Tag` is a struct with the fields `Class` and `Number`, compared with `==`, and `String()` gives the notation. The constants are `miniber.TagBoolean`, `TagInteger`, `TagUTF8String` and so on, and the values of the enums below have the name of the enum in front: `miniber.ClassUniversal`, `ClassContextSpecific`; `miniber.Primitive`, `Constructed`; `miniber.TypeBoolean`, `TypeUTF8String`, `TypeBMPString`.

In Dart a tag is made without `new`, tags are compared with `==`, `tagClass` and `number` give the class and the number, and `toString()` gives the notation. The constants and the values of the enums have a small initial: `Tag.utf8String`, `Classes.contextSpecific`, `ContentTypes.primitive`, `UniversalTypes.bmpString`. NULL is `Tag.asn1Null` and `UniversalTypes.asn1Null`, as `null` is a word of the language.

The enums behind them:

| Enum | Values |
|------|--------|
| `Classes` | `Universal`, `Application`, `ContextSpecific`, `Private` |
| `ContentTypes` | `Primitive`, `Constructed` |
| `UniversalTypes` | the universal tag numbers of X.680: `Boolean` (1), `Integer` (2), `BitString` (3), `OctetString` (4), `Null` (5), `ObjectIdentifier` (6), ... `Sequence` (16), `Set` (17), ... `BmpString` (30) |

A decoded value is a `Node`. Its main properties:

| Property | Meaning |
|----------|---------|
| `Tag`, `Class`, `TagNumber` | The tag. `TagNumber` alone ignores the class. In JavaScript `Class` is `tagClass`, as `class` is a word of the language. |
| `ContentType`, `IsConstructed` | Primitive or constructed. |
| `Contents` | The contents octets (`byte[]`; JavaScript: `Uint8Array`). For a constructed node, the encoding of its inner nodes. |
| `Nodes` | The inner nodes of a constructed node (`null` for a primitive one). |
| `Length` | The length of the contents. |
| `IdentifierOctets`, `LengthOctets` | The octets as they were in the data, read-only. |
| `IndefiniteLength` | `true` if the length was in the indefinite form (`0x80` ... `00 00`). |
| `Offset` | Where the node starts in the decoded data. |

`ToString()` gives a one-line summary, e.g. `0x1A (9F 1A): Class=ContextSpecific, ContentType=Primitive, Length=2`.

Nodes don't change once made: every property is read-only, and so is a `Nodes` list. What a node says about itself (tag, length, contents, inner nodes) is therefore always consistent. To change a tree, build a new one: with the factory methods of [chapter 9](Building-nodes), or from an existing node with `WithContents` and `WithNodes`.

In Go a node is a `*miniber.Node` and its properties are methods: `node.Tag()`, `node.Contents()`, `node.Nodes()`. `Contents` is a `[]byte`, `Nodes()` is `nil` for a primitive node, and `String()` gives the summary. The methods can be called on a `nil` node, which a search that finds nothing gives: the readers return an error for it, so a path needs no check at every step.

In Dart the properties are getters with a small initial: `node.tag`, `node.tagClass` for `Class`, `node.contents` (a `Uint8List`), `node.nodes`, which is `null` for a primitive node.

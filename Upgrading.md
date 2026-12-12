*This page is about the .NET library. The npm package began with what version 4.4.1 does, and has no earlier version to upgrade from.*

## Upgrading from 3.x

Version 4 changes the names of the classes generated for parameterized types (`SIGNED{TBSCertificate}`, [chapter 14](Generated-code)). Nothing else needs changes: the library itself, and the classes generated for the other types, are used as before. The compiler points at every name that changed.

| 3.x | 4.0 |
|-----|-----|
| The class of a type that is a parameterized type with its parameters, `Certificate ::= SIGNED{TBSCertificate}`: `SIGNED` (then `SIGNED2`, `SIGNED3` for the other uses), decoded with `DecodeCertificate` of the module class | `Certificate`, with `Certificate.Decode(data)` and `Encode()` like the other classes; `DecodeCertificate` of the module class is still there, and gives a `Certificate` |
| The class of a use inside another type, `pair Pair{BOOLEAN}`: `Pair` (then `Pair2` for `Pair{UTF8String}`) | `PairBoolean`, `PairUTF8String`: the type and what is given for its parameters |
| These classes are beside the types of the module that defines the parameterized type | They are beside the types of the module that uses it: their namespace can change |

Other changes of behavior:

* **Sets of values are types.** `Small INTEGER ::= { 1 | 2 | 3 }` was skipped with a diagnostic; it is now a type of the module, with `Decode...` and `Encode...` methods in generated code, and `DecodeOptions.CheckConstraints` checks its values.
* **Object sets that were skipped are read.** Sets written with `EXCEPT`, `INTERSECTION` or parameterized objects are in the schema, and the types that depend on them are found when decoding: where `DefinedValue` was null, it can now have the value.

## Upgrading from 2.x

Version 3 makes nodes read-only. Code that only decodes, reads and encodes compiles as it is; code that changed nodes in place needs the changes below. The compiler points at every one of them.

| 2.x | 3.0 |
|-----|-----|
| `node.TryParseSubNodes()` then `node.Nodes` | `node.TryParseSubNodes(out Nodes? inner)` then `inner`: the node is not changed |
| `node.Contents = bytes` | `node.WithContents(bytes)`, a new node |
| `node.Nodes.Add(x)`, `node.Nodes[i] = x`, `node.Nodes = ...` | `node.WithNodes(...)`, a new node with those inner nodes |
| `node.TagNumber = ...`, `node.Class = ...` | `node.Implicit(tag)`, or `Node.Create(tag, ...)` |
| `new Node { ... }` | `Node.Create(tag, contents)`, `Node.Create(tag, nodes)` or the factory methods (`Node.Integer`, `Node.Sequence`...) |
| `new Nodes()` | `Nodes.Empty`; a list of nodes of your own is a `List<Node>` |
| `List<Node> list = nodes` | `Nodes list = nodes`, or `nodes.ToList()` for a list to change |
| `node.IdentifierOctets`, `node.LengthOctets` as `List<byte>` | `IReadOnlyList<byte>`: add `.ToArray()` or `.ToList()` where a list or an array is needed |
| `node.IndefinitiveLength`, `node.LengthOctects` (obsolete since 2.0) | `node.IndefiniteLength`, `node.LengthOctets` |

Other changes of behavior:

* **REAL is a number.** In generated classes a REAL property is a `double` (it was a `Node`), and so is a REAL read with `AsDynamic()`. `Asn1Element.Value` of a REAL is still its node; `Asn1Element.Real` gives the number.
* **Strict decoding checks REAL.** `RequireDer` and `RequireCer` reject a REAL that is not in the canonical form (X.690 11.3).
* **Constraints.** `DecodeOptions.CheckConstraints` interprets the whole constraint notation ([chapter 12](Decoding-with-a-schema)): permitted alphabets, inner subtyping and the others were not read in 2.4.

MiniBer is an ASN.1 parser and encoder for .NET, JavaScript and TypeScript: BER, DER, CER and any TLV made the same way, with JSON (JER) and XML (BASIC-XER) when there is a schema. The [README](https://github.com/spallaro/MiniBer#readme) has the overview and how to install it; this wiki is the guide.

It describes the latest version. What changed from one version to another is in the [CHANGELOG](https://github.com/spallaro/MiniBer/blob/main/CHANGELOG.md).

## Guide

The examples assume `using MiniBer;` and, from [chapter 11](ASN.1-modules), `using MiniBer.Schema;`. In a file that also has `using System.Text;`, `Decoder` and `Encoder` are ambiguous with `System.Text.Decoder` and `System.Text.Encoder` (CS0104): write `MiniBer.Decoder` and `MiniBer.Encoder`, or add `using Decoder = MiniBer.Decoder;` and `using Encoder = MiniBer.Encoder;`. Hexadecimal output is written as space-separated bytes, as `BitConverter.ToString(bytes).Replace('-', ' ')` gives it.

1. [Tags, classes and nodes](Tags,-classes-and-nodes): what a tag is, the classes, primitive and constructed nodes.
2. [Decoding](Decoding): bytes to nodes, the options, parts of an array.
3. [Navigating nodes](Navigating-nodes): finding nodes by tag, by position and by path.
4. [Encodings inside OCTET STRINGs](Encodings-inside-OCTET-STRINGs): an encoding carried as the contents of another value.
5. [Reading values](Reading-values): integers, strings, times, bit strings, object identifiers.
6. [Strict DER and CER](Strict-DER-and-CER): refusing what is not valid DER or CER.
7. [Data without contents](Data-without-contents): tags and lengths alone, for data too large to keep.
8. [Untrusted data and errors](Untrusted-data-and-errors): limits, and the exceptions thrown.
9. [Building nodes](Building-nodes): making nodes, and changed copies of them.
10. [Encoding](Encoding): nodes to bytes, in BER, DER or CER.
11. [ASN.1 modules](ASN.1-modules): what is read in an ASN.1 module, and what is not.
12. [Decoding with a schema](Decoding-with-a-schema): values by type and component name, with constraints.
13. [Encoding with a schema](Encoding-with-a-schema): values from dictionaries, JSON and XML.
14. [Generated C# classes](Generated-CSharp-classes): the source generator, and what it writes for each type.
15. [Platforms, AOT and trimming](Platforms,-AOT-and-trimming): the frameworks, Native AOT, trimming.

## More

* [API Reference](API-Reference): the classes and their members, in tables.
* [Upgrading](Upgrading): from version 3 and from version 2.
* [MiniBer Explorer](MiniBer-Explorer): the Windows program and the web page that show what the library reads.
* [JavaScript and TypeScript](JavaScript-and-TypeScript): the npm package, and how the two libraries are kept the same.
* [Building and testing](Building-and-testing): the examples, the tests, the package, the static analysis.

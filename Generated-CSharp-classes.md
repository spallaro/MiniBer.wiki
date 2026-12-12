The package includes a source generator: add ASN.1 modules to a project as `AdditionalFiles` (`.asn` or `.asn1`), and it generates a C# class for each type at compile time.

```xml
<ItemGroup>
  <PackageReference Include="MiniBer" Version="4.5.0" />
  <AdditionalFiles Include="Schemas\*.asn" />
</ItemGroup>
<PropertyGroup>
  <!-- Optional: the namespace of the generated classes (default: RootNamespace + ".Asn1"). -->
  <MiniBerNamespace>MyApp.Asn1</MiniBerNamespace>
</PropertyGroup>
```

The generator needs the .NET 8 SDK (8.0.100) or Visual Studio 17.8, or later; the project itself can target any of the supported frameworks. All the modules in `AdditionalFiles` are parsed together, so they can import from each other.

Each module gets a namespace (`MyApp.Asn1.Shop`), with:

* a class per SEQUENCE, SET and CHOICE, with `static Decode(byte[] data, DecodeOptions options = None)`, `static Decode(data, options, maxDepth, maxNodes)` (the limits of [chapter 8](Untrusted-data-and-errors)), `Encode(EncodingRules rules = Der)`, and `ToJson`/`FromJson` and `ToXml`/`FromXml` for the JSON and XML forms of [chapter 13](Encoding-with-a-schema);
* an enum per ENUMERATED and per BIT STRING with named bits;
* a static class named after the module (`ShopModule`) with the OBJECT IDENTIFIER values as `const string`, the INTEGER values as `const long`, and `Decode...`/`Encode...` methods for every type, also those that have no class (`ShopModule.EncodeStatus(Status.Delivered)`).

With `Shop.asn` from [chapter 11](ASN.1-modules):

```csharp
using MyApp.Asn1.Shop;

var order = new Order
{
    Id = 42,
    Customer = "Mario Rossi",
    Status = Status.Shipped,
    Items = [new Item { Code = "A-100", Quantity = 2 }, new Item { Code = "B-200", Quantity = 1 }],
    Payment = new Payment { Cash = Asn1Null.Value },
};

byte[] der = order.Encode();                         // the same bytes as shop.Encode in chapter 13
Order back = Order.Decode(der, DecodeOptions.RequireDer);
string id = ShopModule.IdShop;                       // "1.2.380.1"
```

A required SEQUENCE OF or SET OF (`Items`) starts as an empty list, so `Items = { ... }` and `order.Items.Add(...)` work as well as `Items = [...]`; an OPTIONAL one starts as `null`, which means absent. The other required components of reference types (`Customer`) start as `null` and must be set.

| ASN.1 | C# |
|-------|----|
| SEQUENCE, SET | `sealed partial class`, a property per component (nullable if OPTIONAL; DEFAULT values as initial values) |
| CHOICE | `sealed partial class` with `Choice` (an enum of the alternatives) and a nullable property per alternative: setting one chooses it |
| SEQUENCE OF, SET OF | `List<T>` |
| ENUMERATED | `enum : long` |
| BIT STRING with named bits | `[Flags] enum : ulong`; a bit that is set and has no name is kept as its value (`(Rights)(1UL << 5)`) |
| BOOLEAN, NULL | `bool`, `Asn1Null` |
| INTEGER | `int` or `long` when a range constraint fits (also with value references, e.g. `(0..maxInt)`), otherwise `BigInteger`: `id INTEGER (0..4294967295)` is `long`, `quantity INTEGER (1..1000)` is `int` |
| OCTET STRING, BIT STRING | `byte[]`, `BitString` |
| OBJECT IDENTIFIER, RELATIVE-OID, character strings | `string` |
| UTCTime, GeneralizedTime | `DateTimeOffset` |
| REAL | `double` |
| ANY, open types, types of modules not given, EXTERNAL | `Node` |
| Parameterized types (`Pair{BOOLEAN}`) | A class for each way the type is used; the same parameters give the same class. A type that is such a use gives the class its name, with `Decode` and `Encode`: `Certificate ::= SIGNED{TBSCertificate}` is `Certificate`. Otherwise the class is beside the types of the module that uses it, named after the parameterized type and what is given for its parameters: `PairBoolean`, `PairUTF8String`, `AlgorithmIdentifierSignatureAlgorithms`, `DirectoryStringUbName`; a set written in place has no name, and the class takes that of the ASN.1 class (`AlgorithmIdentifierDigestAlgorithm`) or a number (`Extension2`) |
| Open types whose type an object set gives, OCTET STRING with `CONTAINING` | `Node` and `byte[]`, as they are encoded, and one more read-only property with the value as it was decoded, named after the first with `Decoded`: `extension.ExtnValueDecoded`. Its type is the one the schema says for a contents constraint with a plain type (`OCTET STRING (CONTAINING Level)` gives a `Level?`); for a type found in an object set it depends on the data, and the property is an `object?` to cast: `(BasicConstraints)extension.ExtnValueDecoded!`. A list of such values (`values SET OF ATTRIBUTE.&Type(...)`) gives a `List<object?>`. The property is null if no type was found, or if the object was not decoded; it is not used to encode: set the first one, e.g. `extension.ExtnValue = basicConstraints.Encode()` |

Names follow C#: `tbsCertificate` becomes `TbsCertificate`, `KDC-REQ` becomes `KDCREQ`, `id-shop` becomes `IdShop`; a name already taken gets a number (`Name2`): a CHOICE alternative called `none` becomes `None2`, because `Alternatives.None` means that nothing is chosen.

**Values out of their types.** `Decode` throws `Asn1ParseException` when an INTEGER doesn't fit the `int` or `long` of its property, when an ENUMERATED is not one of the items (an extensible ENUMERATED keeps it, as an enum value without a name), and when a BIT STRING with named bits has a bit set after the first 64, which its enum can't hold. A value that fits the property but is out of its range, such as 5000 for `INTEGER (1..1000)`, is rejected only with `DecodeOptions.RequireDer` or `RequireCer`. `Encode` doesn't check ranges.

**CHOICE.** `Choice` says which alternative is set (`None` if none is); setting an alternative chooses it and clears the others; setting the chosen one to `null` goes back to `None`.

```csharp
var payment = new Payment { Card = [0x01, 0x02] }; // Choice: Payment.Alternatives.Card
payment.Cash = Asn1Null.Value;                     // Choice: Cash; Card is now null
payment.Cash = null;                               // Choice: None
```

**Extensions.** Classes of extensible types (with `...`) keep what later versions add: SEQUENCE and SET classes in `UnknownExtensions`, CHOICE classes in `UnknownAlternative`; both are encoded back.

**Inner types.** A CHOICE or SEQUENCE written inside a component becomes a nested class, named after the component (`LDAPMessage.ProtocolOpChoice`). Components included with `COMPONENTS OF` are copies, so their inner types are generated again in each class: `BindResponse.ResultCodeKind` and `LDAPResult.ResultCodeKind` are different enums. OCTET STRINGs implicitly tagged as a string type, as in 1988 modules (`UTF8String ::= [UNIVERSAL 12] IMPLICIT OCTET STRING`), are `string`.

**Adding members.** The classes are `partial`, so they can be extended in the same namespace:

```csharp
namespace MyApp.Asn1.Shop
{
    public sealed partial class Order
    {
        public string Summary() => $"#{Id} {Customer}, {Items.Count} items";
    }
}
```

**A real example: an X.509 certificate**, with the RFC 5280 modules as `AdditionalFiles`:

```csharp
using MyApp.Asn1.PKIX1Explicit88;
using MyApp.Asn1.PKIX1Implicit88;

Certificate certificate = Certificate.Decode(cert.RawData, DecodeOptions.RequireDer);
DateTimeOffset notAfter = certificate.TbsCertificate.Validity.NotAfter.UtcTime!.Value;
foreach (Extension extension in certificate.TbsCertificate.Extensions!)
{
    if (extension.ExtnID == PKIX1Implicit88Module.IdCeKeyUsage)
    {
        KeyUsage usage = PKIX1Implicit88Module.DecodeKeyUsage(extension.ExtnValue); // DigitalSignature, KeyCertSign
    }
}

var keyUsage = new Extension
{
    ExtnID = PKIX1Implicit88Module.IdCeKeyUsage,
    ExtnValue = PKIX1Implicit88Module.EncodeKeyUsage(KeyUsage.DigitalSignature | KeyUsage.KeyCertSign),
};
byte[] der = keyUsage.Encode(); // 30 0B 06 03 55 1D 0F 04 04 03 02 02 84
```

**Diagnostics.** Problems in the modules are reported by the compiler, at the line of the `.asn` file:

| Id | Severity | Meaning |
|----|----------|---------|
| MBG001 | Error | ASN.1 error: syntax, unknown type, invalid value. |
| MBG002 | Warning | Construct not supported (parameterization, table constraints...), or an import from a module not given. |
| MBG003 | Warning | Part of a type not generated, e.g. two components without a name that `COMPONENTS OF` brings into one type. |
| MBG900 | Error | The generator itself failed: please report it. |

An expected MBG002 (a module imported but not needed) can be silenced with `<NoWarn>$(NoWarn);MBG002</NoWarn>`.

The classes are generated from the modules embedded in the assembly, and decode and encode through `Asn1Schema`: they follow the same rules as chapters [12](Decoding-with-a-schema) and [13](Encoding-with-a-schema).

**Referencing the generator from source.** With the package, nothing else is needed. When building against the MiniBer repository instead (`ProjectReference`), reference the generator as an analyzer and make the namespace properties visible to it, as `MiniBer.UnitTests` does:

```xml
<ItemGroup>
  <ProjectReference Include="..\MiniBer\MiniBer.csproj" />
  <ProjectReference Include="..\MiniBer.Generator\MiniBer.Generator.csproj" OutputItemType="Analyzer" ReferenceOutputAssembly="false" />
  <CompilerVisibleProperty Include="MiniBerNamespace" />
  <CompilerVisibleProperty Include="RootNamespace" />
</ItemGroup>
```

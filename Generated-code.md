The four libraries write code from ASN.1 modules, so that a value is an object of the program with a member for each component, checked by the compiler:

| | C# | TypeScript | Go | Dart |
|---|----|------------| --- | --- |
| What writes it | A source generator in the NuGet package, at compile time | The `miniber generate` tool of the npm package, when it is run | The `miniber generate` command of the Go module, when it is run | The `generate` command of the Dart package, when it is run |
| What it writes | A class for each SEQUENCE, SET and CHOICE, enums, a static class for each module | A type for each type of a module, and a constant with the same name that decodes and encodes its values | A type for each type of a module, and a variable that decodes and encodes its values | A class for each SEQUENCE and SET, a sealed class for each CHOICE, an enum for each ENUMERATED, each with what decodes and encodes its values |
| The values | Objects of those classes | Plain objects, arrays, strings and numbers | Structs, slices, strings and numbers | Objects of those classes |
| Decoding and encoding | `Order.Decode(data)`, `order.Encode()` | `Order.decode(data)`, `Order.encode(order)` | `OrderCodec.Decode(data, options)`, `OrderCodec.Encode(order, rules)` | `Order.decode(data)`, `order.encode()` |

Both go through the schema of chapters [12](Decoding-with-a-schema) and [13](Encoding-with-a-schema), and follow the same rules. JavaScript without TypeScript has the same plain values, without the types: see "Without generating" at the end of this page.

## C#: the source generator

The NuGet package includes a source generator: add ASN.1 modules to a project as `AdditionalFiles` (`.asn` or `.asn1`), and it generates a C# class for each type at compile time.

```xml
<ItemGroup>
  <PackageReference Include="MiniBer" Version="4.5.2" />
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

**Values out of their types (C#).** `Decode` throws `Asn1ParseException` when an INTEGER doesn't fit the `int` or `long` of its property, when an ENUMERATED is not one of the items (an extensible ENUMERATED keeps it, as an enum value without a name), and when a BIT STRING with named bits has a bit set after the first 64, which its enum can't hold. A value that fits the property but is out of its range, such as 5000 for `INTEGER (1..1000)`, is rejected only with `DecodeOptions.RequireDer` or `RequireCer`. `Encode` doesn't check ranges.

**CHOICE (C#).** `Choice` says which alternative is set (`None` if none is); setting an alternative chooses it and clears the others; setting the chosen one to `null` goes back to `None`.

```csharp
var payment = new Payment { Card = [0x01, 0x02] }; // Choice: Payment.Alternatives.Card
payment.Cash = Asn1Null.Value;                     // Choice: Cash; Card is now null
payment.Cash = null;                               // Choice: None
```

**Extensions (C#).** Classes of extensible types (with `...`) keep what later versions add: SEQUENCE and SET classes in `UnknownExtensions`, CHOICE classes in `UnknownAlternative`; both are encoded back.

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

**Diagnostics (C#).** Problems in the modules are reported by the compiler, at the line of the `.asn` file:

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

## TypeScript: the `miniber generate` tool

The npm package has a tool that writes TypeScript for ASN.1 modules: for each type of a module, a TypeScript type that describes its values, and a constant with the same name (an `Asn1Codec`) that decodes and encodes them.

```
npx miniber generate schemas --out src/asn1
```

It takes files of modules, or folders (a folder stands for its `.asn` and `.asn1` files), and writes in the folder of `--out` a file for each module, named after it, and `asn1Schema.ts`, which holds the modules themselves. Modules that import from each other are given together.

| Option | Meaning |
|--------|---------|
| `--out <folder>` | The folder to write the files in; it is created if it doesn't exist. |
| `--package <name>` | The name the library is imported with. Default: `miniber`. |
| `--import-extension <extension>` | The extension the files import each other with. Default: `.js`; `""` for a bundler. |

Problems in the modules are written with their line, and nothing is generated; what could not be resolved (an import from a module not given) is a warning. `generateTypeScript(texts, options)` does the same in a program, and gives the files as text (`files`, each with `name` and `text`, and `warnings`).

With `Shop.asn` from [chapter 11](ASN.1-modules) in the folder `schemas`, `Shop.ts` has, with a comment on each type that says its ASN.1:

```ts
export const idShop = "1.2.380.1";

export interface Order {
    id: number;
    customer: string;
    /** Has a DEFAULT: can be left out. */
    express?: boolean;
    status: Status;
    items: Item[];
    payment?: Payment;
    /** Components of later versions of the type, kept as they are. */
    unknownExtensions?: miniber.Node[];
}
export const Order = new miniber.Asn1Codec<Order>(schema, "Shop.Order");

export interface Item {
    code: string;
    quantity: number;
}
export const Item = new miniber.Asn1Codec<Item>(schema, "Shop.Item");

export type Status = "received" | "shipped" | "delivered";
export const Status = new miniber.Asn1Codec<Status>(schema, "Shop.Status");

export type Payment = { card: Uint8Array } | { cash: null };
export const Payment = new miniber.Asn1Codec<Payment>(schema, "Shop.Payment");
```

```ts
import { DecodeOptions } from "miniber";
import { Order, Status, idShop } from "./asn1/Shop.js";

const order: Order = {
    id: 42,
    customer: "Mario Rossi",
    status: "shipped",
    items: [{ code: "A-100", quantity: 2 }, { code: "B-200", quantity: 1 }],
    payment: { cash: null },
};
const der = Order.encode(order);                          // the same bytes as shop.encode in chapter 13
const back = Order.decode(der, DecodeOptions.RequireDer); // an Order: back.express is false
if (back.payment !== undefined && "card" in back.payment) {
    back.payment.card;                                    // a Uint8Array
}
Order.toJson(order);                                      // and fromJson, toXml, fromXml
Status.encode("delivered");                               // 0A 01 02
```

The values are plain objects, arrays, strings and numbers: nothing to construct, and they can be compared, copied and written as they are.

**ASN.1 and TypeScript.**

| ASN.1 | TypeScript |
|-------|------------|
| SEQUENCE, SET | an `interface` with a property for each component, optional if the component is OPTIONAL or has a DEFAULT |
| CHOICE | a union of objects with one property each, the alternative: `{ card: Uint8Array } \| { cash: null }` |
| SEQUENCE OF, SET OF | an array |
| ENUMERATED | the names of the items: `"received" \| "shipped"` |
| BIT STRING with named bits | an array of the names of the bits set; a bit that is set and has no name is in the array as its number: `("read" \| "write" \| number)[]` |
| BOOLEAN, NULL | `boolean`, `null` |
| INTEGER | `number` when a range constraint says that every value is a safe integer (also with value references, `(0..maxInt)`), otherwise `bigint` |
| REAL | `number` |
| OCTET STRING, BIT STRING | `Uint8Array`, `BitString` |
| OBJECT IDENTIFIER, RELATIVE-OID, character strings, DATE and the other times of X.680 | `string` |
| UTCTime, GeneralizedTime | `Asn1Time`; a `Date` is accepted to encode |
| ANY, open types, types of modules not given, EXTERNAL | `Node` |
| Parameterized types (`Pair{BOOLEAN}`) | A type for each way the type is used, named as the C# classes are: a type that is such a use gives it its name (`Certificate ::= SIGNED{TBSCertificate}` is `Certificate`), the others are named after the parameterized type and its parameters (`PairBoolean`) |
| Open types whose type an object set gives, OCTET STRING with `CONTAINING` | `Node` and `Uint8Array`, as they are encoded, and one more read-only property with the value as it was decoded, named after the first with `Decoded`: `extension.extnValueDecoded`. Its type is the one the schema says for a contents constraint with a plain type; for a type found in an object set it depends on the data, and the property is `unknown`, to cast: `cms.contentDecoded as SignedData`. It is absent if no type was found, or if the object was not decoded, and it is not used to encode |

**Names (TypeScript).** Properties and constants are named after the components and the values, without hyphens: `ship-to` is `shipTo`, `id-shop` is `idShop`; types keep their name, `KDC-REQ` is `KDCREQ`. A name already taken gets a number (`aB2`), and a constant that would be a reserved word an underscore (`default_`). A type written inside a component is written inside its property, and has no name of its own. A type of another module is imported from the file of that module.

**DEFAULT (TypeScript).** A component with a DEFAULT can be left out, and a value equal to the DEFAULT is not encoded. Decoding gives the DEFAULT when the component is absent, for the values [chapter 12](Decoding-with-a-schema) lists. The property is absent for a NULL, and for a DEFAULT that is not a value of its type.

**Values out of their types (TypeScript).** `decode` throws `Asn1ParseError` when an INTEGER doesn't fit the `number` of its property. A value that fits it but is out of its range, such as 5000 for `INTEGER (1..1000)`, is refused only with `DecodeOptions.CheckConstraints`. An extensible ENUMERATED keeps an item of a later version as its number, a `bigint`. `encode` refuses a property that is not a component, and checks ranges when its third argument is `true`.

**Extensions (TypeScript).** Types with `...` keep what later versions add: an object of a SEQUENCE or SET in `unknownExtensions`, a CHOICE as `{ unknownAlternative: node }`; both are encoded back.

## Go: the `miniber generate` command

The Go module has a command that writes Go for ASN.1 modules: for each type of a module, a Go type for its values, and a variable (a `miniber.Codec`) that decodes and encodes them.

```
go run github.com/spallaro/miniber-go/v4/cmd/miniber generate schemas --out shop
```

It takes files of modules, or folders (a folder stands for its `.asn` and `.asn1` files), and writes in the folder of `--out` a file for each module, named after it (`shop_asn1.go`), and `schema_asn1.go`, which holds the modules themselves. Modules that import from each other are given together. All the modules go in one package, because ASN.1 modules can import from each other in a circle and Go packages can't. The line can be a `//go:generate` comment, so that `go generate` writes the files again.

| Option | Meaning |
|--------|---------|
| `--out <folder>` | The folder to write the files in; it is created if it doesn't exist. |
| `--package <name>` | The name of the package. Default: the name of the folder. |
| `--import <path>` | The path the library is imported with. Default: `github.com/spallaro/miniber-go/v4`. |
| `--int64` | Every INTEGER is an `int64`, also without a range that says it fits one. |

Problems in the modules are written with their line, and nothing is generated; what could not be resolved (an import from a module not given) is a warning. `miniber.GenerateGo(texts, options)` does the same in a program, and gives the files as text (`Files`, each with `Name` and `Text`, and `Warnings`).

With `Shop.asn` from [chapter 11](ASN.1-modules) in the folder `schemas`, `shop_asn1.go` has, with a comment on each type that says its ASN.1:

```go
const (
	IdShop = "1.2.380.1"
)

type Order struct {
	Id       int64  `miniber:"id"`
	Customer string `miniber:"customer"`
	// DEFAULT FALSE: nil stands for it.
	Express *bool    `miniber:"express"`
	Status  Status   `miniber:"status"`
	Items   []Item   `miniber:"items"`
	Payment *Payment `miniber:"payment"`
	// Components of later versions of the type, kept as they are.
	UnknownExtensions []*miniber.Node `miniber:",extensions"`
}

// OrderCodec decodes and encodes the values of Order.
var OrderCodec = miniber.NewLazyCodec[Order](Schema, "Shop.Order")

type Item struct {
	Code     string `miniber:"code"`
	Quantity int64  `miniber:"quantity"`
}

// ItemCodec decodes and encodes the values of Item.
var ItemCodec = miniber.NewLazyCodec[Item](Schema, "Shop.Item")

type Status int64

const (
	StatusReceived  Status = 0
	StatusShipped   Status = 1
	StatusDelivered Status = 2
)
```

and then the method `String` of `Status`, which gives the name of the item, `StatusCodec`, and

```go
// One of the alternatives is set.
type Payment struct {
	Card []byte    `miniber:"card"`
	Cash *struct{} `miniber:"cash"`
}

// PaymentCodec decodes and encodes the values of Payment.
var PaymentCodec = miniber.NewLazyCodec[Payment](Schema, "Shop.Payment")
```

```go
order := shop.Order{
    Id:       42,
    Customer: "Mario Rossi",
    Status:   shop.StatusShipped,
    Items:    []shop.Item{{Code: "A-100", Quantity: 2}, {Code: "B-200", Quantity: 1}},
    Payment:  &shop.Payment{Cash: &struct{}{}},
}
der, err := shop.OrderCodec.Encode(order, miniber.DER)       // the same bytes as shop.Encode in chapter 13
back, err := shop.OrderCodec.Decode(der, miniber.RequireDER) // an Order: *back.Express is false
if back.Payment != nil && back.Payment.Card != nil {
    fmt.Println(len(back.Payment.Card)) // a []byte
}
json, err := shop.OrderCodec.ToJSON(order, false)                            // and FromJSON, ToXML, FromXML
delivered, err := shop.StatusCodec.Encode(shop.StatusDelivered, miniber.DER) // 0A 01 02
```

**ASN.1 and Go.**

| ASN.1 | Go |
|-------|----|
| SEQUENCE, SET | a `struct` with a field for each component, tagged with its name; a component that is OPTIONAL or has a DEFAULT is a pointer, or a slice or a `[]byte`, and `nil` when it is absent |
| CHOICE | a `struct` with a pointer for each alternative: one of them is set |
| SEQUENCE OF, SET OF | a slice; a `nil` slice that must be there is an empty list |
| ENUMERATED | an integer type with a constant for each item, named after the type and the item (`StatusShipped`); `String` gives the name |
| BIT STRING with named bits | a `miniber.BitString`, with a constant for the position of each named bit: `bits.Bit(FlagsRead)` |
| BOOLEAN, NULL | `bool`, `struct{}` |
| INTEGER | `int64` when a range constraint says that every value fits one, otherwise `*big.Int`; with `--int64`, always an `int64` |
| REAL | `float64` |
| OCTET STRING, BIT STRING | `[]byte`, `miniber.BitString` |
| OBJECT IDENTIFIER, RELATIVE-OID, character strings, DATE and the other times of X.680 | `string` |
| UTCTime, GeneralizedTime | `time.Time` |
| ANY, open types, types of modules not given, EXTERNAL | `*miniber.Node` |
| Parameterized types (`Pair{BOOLEAN}`) | A type for each way the type is used, named as the C# classes are (`PairBoolean`) |
| Open types whose type an object set gives, OCTET STRING with `CONTAINING` | `*miniber.Node` and `[]byte`, as they are encoded, and one more field with the value as it was decoded, named after the first with `Decoded`: a `*miniber.Element` for a type found in an object set, the Go type for a contents constraint with a plain type. It is not used to encode. |

**Names (Go).** Fields, constants and types are named after the components, the values and the types, without hyphens and with a capital initial: `ship-to` is `ShipTo`, `id-shop` is `IdShop`. A type written inside a component has a type of its own, named after the type it is in and the component (`OrderPayment`). A type with the same name in two modules takes the name of its module in front. The tag of a field is the name of the component in the module, which is how the `Codec` finds it.

**DEFAULT (Go).** A component with a DEFAULT can be left `nil`, and a value equal to the DEFAULT is not encoded. Decoding gives the DEFAULT when the component is absent.

**Values out of their types (Go).** `Decode` returns a `*miniber.ParseError` when an INTEGER doesn't fit the `int64` of its field. A value that fits it but is out of its range is refused only with `miniber.CheckConstraints`; `EncodeChecked` checks the constraints before encoding. A CHOICE with no alternative set, or with more than one, is not encoded: `Encode` returns a `*miniber.ValueError`.

**Extensions (Go).** Types with `...` keep what later versions add: a struct of a SEQUENCE or SET in its field `UnknownExtensions`, one of a CHOICE in `UnknownAlternative`; both are encoded back.

## Dart: the `generate` command

The Dart package has a command that writes Dart for ASN.1 modules: a class for each SEQUENCE and SET, a sealed class for each CHOICE and an enum for each ENUMERATED, each with what decodes and encodes its values.

```
dart run miniber:generate schemas --out lib/src/asn1
```

It takes files of modules, or folders (a folder stands for its `.asn` files), and writes in the folder of `--out` one library: `schema_asn1.dart`, which holds the modules themselves, and a part of it for each module, named after it (`shop_asn1.dart`). Modules that import from each other are given together. All the modules go in one library, so a program imports `schema_asn1.dart` alone.

| Option | Meaning |
|--------|---------|
| `--out <folder>` | The folder to write the files in; it is created if it doesn't exist. Required. |
| `--library <name>` | The name of the file of the library. Default: `schema_asn1.dart`. |
| `--import <uri>` | What the code imports the library from. Default: `package:miniber/miniber.dart`. |
| `--int` | Every INTEGER is an `int`, also without a range that says it is exact everywhere. |
| `--no-format` | The files are left as they are written, not formatted with `dart format`. |

Problems in the modules are written with their line, and nothing is generated; what could not be resolved (an import from a module not given) is a warning. `generateDart(texts)` does the same in a program, and gives the files as text (`files`, each with `name` and `text`, and `warnings`), not formatted; its `options`, a `GenerateOptions`, are those of the command (`allInt`, `library`, `import`).

With `Shop.asn` from [chapter 11](ASN.1-modules) in the folder `schemas`, `shop_asn1.dart` has, with a comment on each type that says its ASN.1:

```dart
const idShop = '1.2.380.1';

final class Order {
  Order({
    required this.id,
    required this.customer,
    this.express = false,
    required this.status,
    required this.items,
    this.payment,
    List<Node>? unknownExtensions,
  }) : unknownExtensions = unknownExtensions ?? [];

  int id;

  String customer;

  /// DEFAULT FALSE.
  bool express;

  Status status;

  List<Item> items;

  Payment? payment;

  /// Components of later versions of the type, kept as they are.
  List<Node> unknownExtensions;

  // ...
}
```

where `// ...` stands for what decodes and encodes an `Order`: the constructor `Order.fromElement`, `toValue`, the static `codec` (an `Asn1Codec<Order>`), `decode`, `encode`, `fromJsonText`, `toJsonText`, `fromXmlText` and `toXmlText`. `Item` is a class like it, and then, again without those members:

```dart
enum Status {
  received(0),
  shipped(1),
  delivered(2);

  // ...
}

sealed class Payment {
  // ...
}

final class PaymentCard extends Payment {
  PaymentCard(this.value) : super._();

  Uint8List value;

  // ...
}

final class PaymentCash extends Payment {
  PaymentCash() : super._();

  // ...
}
```

A program imports the library (`import 'src/asn1/schema_asn1.dart';`), and the values are its objects:

```dart
final order = Order(
    id: 42,
    customer: 'Mario Rossi',
    status: Status.shipped,
    items: [Item(code: 'A-100', quantity: 2), Item(code: 'B-200', quantity: 1)],
    payment: PaymentCash());

final der = order.encode();                                        // the same bytes as shop.encode in chapter 13
final back = Order.decode(der, options: DecodeOptions.requireDer); // an Order: back.express is false
switch (back.payment) {
  case PaymentCard(:final value):
    print(value.length);                                           // a Uint8List
  case PaymentCash():
    print('cash');                                                 // cash
  case null:
    print('absent');
}
back.customer = 'Anna Bianchi';                                    // the fields can be changed: decode, change, encode again
final json = back.toJsonText();                                    // and fromJsonText, toXmlText, fromXmlText
final delivered = Status.codec.encode(Status.delivered);           // 0A 01 02
final id = idShop;                                                 // "1.2.380.1"
```

Each class has `decode`, `encode`, `fromJsonText`, `toJsonText`, `fromXmlText` and `toXmlText`, and a `codec` (`Order.codec`, an `Asn1Codec<Order>`) with the same and more: `decodeNode`, `toNode`, the limits of `decode` ([chapter 8](Untrusted-data-and-errors)). An enum has the `codec`, and the `number` of each item. The classes don't define `==` or `toString`.

The code has in itself what turns the objects into the values of the schema: no reflection, no build step other than the command, nothing but the package to depend on. So it runs on Flutter and on the web too.

**ASN.1 and Dart.**

| ASN.1 | Dart |
|-------|------|
| SEQUENCE, SET | a `final class`, with a field and a named parameter for each component: `required`, or nullable when the component is OPTIONAL |
| A component with a DEFAULT | the parameter has the default when it is a BOOLEAN, an INTEGER that is an `int` or an ENUMERATED; otherwise it is nullable, and `null` stands for the default |
| CHOICE | a `sealed class`, with a class for each alternative, named after the type and the alternative: `PaymentCash()`, `PaymentCard(value)` |
| SEQUENCE OF, SET OF | `List<T>` |
| ENUMERATED | an `enum`, with the `number` of each item; one that later versions can add to (`...`) has the item `unknown` too |
| BIT STRING with named bits | a `BitString`, and a class beside it, named after the type with `Bits`, with a constant for the position of each named bit: `bits[RightsBits.read]` |
| BOOLEAN | `bool` |
| NULL | nothing when it must be there, a `bool` when it is OPTIONAL |
| INTEGER | `int` when a range constraint says that its values are exact everywhere, the web included (within ±(2^53 − 1)), otherwise `BigInt`; with `--int`, always an `int` |
| REAL | `double` |
| OCTET STRING, BIT STRING | `Uint8List`, `BitString` |
| OBJECT IDENTIFIER, RELATIVE-OID, character strings, DATE and the other times of X.680 | `String` |
| UTCTime, GeneralizedTime | `DateTime` |
| ANY, open types | `Node` |
| Open types whose type an object set gives, OCTET STRING with `CONTAINING` | `Node` and `Uint8List`, as they are encoded, and one more field with the value as it was decoded, named after the first with `Decoded`: an `Asn1Element?` for a type found in an object set (`valueDecoded`), the Dart type for a contents constraint with a plain type. It is not used to encode. |

**Names (Dart).** Fields, constants and the items of an enum are named after the components, the values and the items, without hyphens and with a small initial: `ship-to` is `shipTo`, `id-shop` is `idShop`. A name already taken gets a number (`aB2`), and one that is a reserved word an underscore (`default_`). A type written inside a component has a type of its own, named after the type it is in and the component (`OrderPayment`). A type that is not a class (`Ids ::= SEQUENCE OF OBJECT IDENTIFIER`) is a `typedef`, with a codec beside it: `idsCodec`. A type with the same name in two modules, or with a name of Dart or of the library (`List`), takes the name of its module in front (`DemoList`).

**DEFAULT (Dart).** A component with a DEFAULT can be left out of the constructor, and a value equal to the DEFAULT is not encoded. Decoding gives the DEFAULT when the component is absent.

**Values out of their types (Dart).** `decode` throws `Asn1ParseException` when an INTEGER doesn't fit the `int` of its field. A value that fits it but is out of its range, such as 5000 for `INTEGER (1..1000)`, is refused only with `DecodeOptions.checkConstraints`; `encode(checkConstraints: true)` checks the constraints before encoding.

**Extensions (Dart).** Types with `...` keep what later versions add: a class of a SEQUENCE or SET in its field `unknownExtensions`, a CHOICE as one more class with the node, named after the type with `Unknown` (`PickUnknown` for `Pick ::= CHOICE { ..., ... }`); both are encoded back. The `unknown` item of an ENUMERATED doesn't keep its number, and can't be encoded.

**Times (Dart).** A `DateTime` has no offset, and on the web it stops at the millisecond.

## Without generating

`Asn1Codec` is part of the library, and gives the same plain values for any type of a schema: `new Asn1Codec(schema, "Order").decode(data)` ([chapter 12](Decoding-with-a-schema), "As plain values"). The generated types only say to the compiler what those values are, so a program in JavaScript uses `Asn1Codec` as it is. In C# the counterpart is `AsDynamic()`, in the same chapter. In Go a `miniber.Codec` works with any struct that has the tags the generator writes, so the types can also be written by hand: `miniber.NewCodec[Order](schema, "Order")`. In Dart an `Asn1Codec<T>` is given the two functions that turn an element into the object and the object into a value to encode, which is what the command writes: without generating, a program reads the elements of [chapter 12](Decoding-with-a-schema) and encodes the maps of [chapter 13](Encoding-with-a-schema).

## The four, side by side

| | C# | TypeScript | Go | Dart |
|---|----|------------| --- | --- |
| A SEQUENCE or SET | `sealed partial class` | `interface` | `struct` | `final class`, with a named parameter for each component |
| A CHOICE | A class with `Choice` and a property for each alternative | An object with one property, the alternative | A struct with a pointer for each alternative | A `sealed class`, with a class for each alternative |
| An ENUMERATED | `enum : long` | The names of the items | An integer type, with a constant for each item | `enum` |
| Named bits | `[Flags] enum : ulong` (the first 64 bits) | An array of names | Constants with the positions of the bits | `BitString`, with constants with the positions of the bits |
| An INTEGER | `int`, `long` or `BigInteger` | `number` or `bigint` | `int64` or `*big.Int` | `int` or `BigInt` |
| A time | `DateTimeOffset` | `Asn1Time` | `time.Time` | `DateTime` |
| A value of the module | `ShopModule.IdShop` | `idShop` | `shop.IdShop` | `idShop` |
| A type without a class | `ShopModule.EncodeStatus(Status.Delivered)` | `Status.encode("delivered")` | `shop.StatusCodec.Encode(shop.StatusDelivered, miniber.DER)` | `Status.codec.encode(Status.delivered)` |
| Later versions | `UnknownExtensions`, `UnknownAlternative` | `unknownExtensions`, `{ unknownAlternative: node }` | `UnknownExtensions`, `UnknownAlternative` | `unknownExtensions`, one more class of the CHOICE, `...Unknown` |
| Problems in the modules | Compiler diagnostics `MBG001`... | Written by the tool, with their line | Written by the command, with their line | Written by the command, with their line |

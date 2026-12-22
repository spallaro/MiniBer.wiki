*Names are written as in C#. In JavaScript, TypeScript and Dart they are the same with a small initial; in Go they are those of the package `miniber`, and what can fail returns an `error`. What differs is said where it does: see [JavaScript and TypeScript](JavaScript-and-TypeScript), [Go](Go) and [Dart](Dart).*

`Asn1Schema.Parse` (Go: `miniber.ParseSchema`) reads ASN.1 module text (X.680) and resolves it: references and imports between the given modules, `COMPONENTS OF`, tags (`EXPLICIT`, `IMPLICIT` and `AUTOMATIC TAGS`), `OBJECT IDENTIFIER` and `INTEGER` values. The next chapters use this module, saved as `Shop.asn`:

```asn1
Shop DEFINITIONS AUTOMATIC TAGS ::= BEGIN
    Order ::= SEQUENCE {
        id        INTEGER (0..4294967295),
        customer  UTF8String,
        express   BOOLEAN DEFAULT FALSE,
        status    Status,
        items     SEQUENCE OF Item,
        payment   Payment OPTIONAL,
        ...
    }
    Item ::= SEQUENCE { code PrintableString, quantity INTEGER (1..1000) }
    Status ::= ENUMERATED { received(0), shipped(1), delivered(2) }
    Payment ::= CHOICE { card OCTET STRING, cash NULL }
    id-shop OBJECT IDENTIFIER ::= { iso member-body 380 1 }
END
```

**C#**

```csharp
using MiniBer.Schema;

Asn1Schema shop = Asn1Schema.Parse(File.ReadAllText("Shop.asn"));

Asn1Type order = shop.GetType("Order");   // or "Shop.Order"
foreach (Asn1Component c in order.Components)
{
    Console.WriteLine(c); // id [0] IMPLICIT INTEGER, customer [1] IMPLICIT UTF8String, express [2] IMPLICIT BOOLEAN DEFAULT FALSE, ...
}

string oid = shop.GetValue("id-shop").Value.ObjectIdentifier!; // "1.2.380.1"
```

**JavaScript / TypeScript**

```ts
const shop = Asn1Schema.parse(shopText);   // shopText: the text of Shop.asn

const order = shop.getType("Order");      // or "Shop.Order"
for (const c of order.components) {
    console.log(String(c)); // id [0] IMPLICIT INTEGER, customer [1] IMPLICIT UTF8String, express [2] IMPLICIT BOOLEAN DEFAULT FALSE, ...
}

const oid = shop.getValue("id-shop").value.objectIdentifier; // "1.2.380.1"
```

**Go**

```go
shop, err := miniber.ParseSchema(shopText) // shopText: the text of Shop.asn

order, err := shop.Type("Order") // or "Shop.Order"
for _, c := range order.Components {
    fmt.Println(c) // id [0] IMPLICIT INTEGER, customer [1] IMPLICIT UTF8String, express [2] IMPLICIT BOOLEAN DEFAULT FALSE, ...
}

idShop, err := shop.Value("id-shop")
oid := idShop.Value.ObjectIdentifier // "1.2.380.1"
```

**Dart**

```dart
final shop = Asn1Schema.parse([shopText]); // shopText: the text of Shop.asn

final order = shop.getType('Order'); // or 'Shop.Order'
for (final c in order.components) {
  print(c); // id [0] IMPLICIT INTEGER, customer [1] IMPLICIT UTF8String, express [2] IMPLICIT BOOLEAN DEFAULT FALSE, ...
}

final oid = shop.getValue('id-shop').value.objectIdentifier; // "1.2.380.1"
```

`Parse` takes one or more texts (`params string[]` or `IEnumerable<string>`; JavaScript: strings, or arrays of strings; Go: strings; Dart: a list of strings, or any other `Iterable` of them), each with one or more modules: modules that import from each other must be parsed together. The library reads no files: the text of a module is given as a string, read however the program reads its files.

The model, to explore a schema. In Go its types have the same names without `Asn1` (`*miniber.Schema`, `Module`, `Type`, `Component`, `ObjectClass`, `Object`, `ObjectSet`), and what the table lists are fields of theirs, or methods when they give a list of a module or of a schema (`schema.Modules()`, `module.Types()`). What is looked up by name returns it with an `error`: `GetType(name)` is `schema.Type(name)`, and so are `Value`, `Class`, `Object` and `ObjectSet`.

| Object | Members |
|--------|---------|
| `Asn1Schema` | `Modules`, `Diagnostics`, `GetModule(name)`, `GetType(name)`/`TryGetType`, `GetValue(name)`/`TryGetValue`, `GetClass(name)`/`TryGetClass`, `GetObject(name)`/`TryGetObject`, `GetObjectSet(name)`/`TryGetObjectSet` (by `Name` or `Module.Name`) |
| `Asn1Module` | `Name`, `ObjectIdentifier`, `TagDefault`, `ExtensibilityImplied`, `Types`, `Values`, `Classes`, `Objects`, `ObjectSets`, `Imports` |
| `Asn1Type` | `Kind` (`Asn1TypeKind`), `Name`, `Module`, `UniversalType`, `Tag` and `TagMode` (here, after automatic tagging: `[0] IMPLICIT`), `Components`, `IsExtensible`, `ElementType` (SEQUENCE OF, SET OF), `NamedNumbers` (INTEGER, ENUMERATED, BIT STRING), `DefinedBy`, `Constraint` (as text, e.g. `(0..4294967295)`), `ReferenceName`, `Target` and `Resolve()` for references, `Line`, `Column` |
| `Asn1Component` | `Name`, `Type`, `IsOptional`, `DefaultValue`, `IsExtensionAddition`, `CanBeAbsent` |
| `Asn1ValueAssignment` | `Name`, `Type`, `Value` (`Asn1Value`: `Kind`, `Text`, `Number`, `ObjectIdentifier`, `Elements`), `Module` |
| `Asn1Class` | `Name`, `Module`, `Fields`, `GetField(name)`, `Syntax` (the `WITH SYNTAX`, as `Asn1SyntaxItem`: `Literal`, `Field` or `Group`), `Line`, `Column` |
| `Asn1ClassField` | `Name` (without the `&`), `Kind` (`Asn1FieldKind`), `Type`, `TypeField`, `ClassName` and `Class`, `IsUnique`, `IsOptional`, `HasDefault`, `DefaultValue`, `DefaultType`, `CanBeAbsent` |
| `Asn1Object` | `Name` (null if written in place), `Class`, `Module`, `Settings`, `object["field"]` (`Asn1FieldSetting`: `Field`, `Name`, `Type`, `Value`, `Object`, `ObjectSet`), `Line`, `Column` |
| `Asn1ObjectSet` | `Name` (null if written in place), `Class`, `Module`, `Objects`, `IsExtensible`, `Find(field, objectIdentifier)`, `Line`, `Column` |

In JavaScript and TypeScript the model is the same, with these differences: `Types`, `Values`, `Classes`, `Objects`, `ObjectSets` and `Imports` of a module are `Map`s by name; the setting of a field of an object is `object.get("field")`; the numbers of the model (`Number` of a value and of a named number) are `bigint`; and the enums are numbers, whose name is `Asn1TypeKind[type.kind]`.

In Dart too the model is the same, with these differences: `types`, `values`, `classes`, `objects`, `objectSets` and `imports` of a module are `Map`s by name; the setting of a field of an object is `object.get("field")`; the numbers of the model (`number` of a value and of a named number) are `BigInt`; the class of a field, of an object and of an object set is `objectClass`, as `class` is a word of the language; and the values of the enums have a small initial (`Asn1TypeKind.reference`, `Asn1FieldKind.fixedTypeValue`), with the name as it is written here in `label` (`type.kind.label` is `Reference`).

`shop.GetType("Status").NamedNumbers` gives `received(0), shipped(1), delivered(2)`; the `status` component of `Order` is a reference (`Kind` `Reference`, `ReferenceName` `Status`) that `Resolve()` turns into the ENUMERATED type.

Supported:

* Types: BOOLEAN, INTEGER (named numbers), ENUMERATED, REAL, NULL, BIT STRING (named bits), OCTET STRING, OBJECT IDENTIFIER, RELATIVE-OID, character strings, time types, SEQUENCE, SET, SEQUENCE OF, SET OF, CHOICE, ANY and ANY DEFINED BY (1988), EXTERNAL, EMBEDDED PDV.
* OPTIONAL, DEFAULT, extension markers `...` and `[[ ]]` groups, `COMPONENTS OF`, `EXTENSIBILITY IMPLIED`.
* Components without a name (1988 syntax, `SEQUENCE { INTEGER, BOOLEAN, Time }`): the first one of a type has the empty name, `""`; the others take the name of their type with a small initial (`boolean`, `time`), and a number when another component has that name (`time2`). So each can be found in an element and given in a dictionary; the same for those that `COMPONENTS OF` brings into a type. In XML the one with the empty name is the element named after its type (`<INTEGER>5</INTEGER>`), as an element can't be without a name.
* Tags: `[n]`, `[APPLICATION n]`, `[UNIVERSAL n]`, `[PRIVATE n]` with `EXPLICIT`/`IMPLICIT`, module default `EXPLICIT`/`IMPLICIT`/`AUTOMATIC TAGS` (tags on untagged CHOICE and ANY stay explicit, X.680 31.2.7).
* `IMPORTS` between the given modules, also of a name the other module imports in turn (`Asn1Module.Imports` names the module that defines it), and from a module named differently but with the same identifier (`FROM PKIX-CommonTypes { ... id-mod-pkixCommon-02(57) }` is from `PKIX-CommonTypes-2009`, which has that identifier), `Module.Type` and `Module.value` references; local definitions take precedence over built-in names (e.g. PKIX redefines `UTF8String`).
* Value assignments: `OBJECT IDENTIFIER` values (including references to other values and well-known names like `iso`, `member-body`) and `INTEGER` values are resolved.
* Constraints are kept as text (`Asn1Type.Constraint`), not checked.
* A set of values of a type (X.680 16.6), `Small INTEGER ::= { 1 | 2 | 3 }` or `CertCheckSet OBJECT IDENTIFIER ::= { id-a | id-b, ... }`: the type with the set as a constraint, `INTEGER (1 | 2 | 3)`.
* Information object classes, objects and object sets (X.681): they are read and kept in the schema, and decoding finds in them the type of a value from its identifier ([chapter 12](Decoding-with-a-schema), "Types found in the object sets").
* A field of a class as a type: `EXTENSION.&id` is a value of the type of the field, `EXTENSION.&ExtnType` an open type. Table constraints (X.682), `({ObjectSet}{@component})`, and contents constraints, `OCTET STRING (CONTAINING Type)`.
* The classes every module has, `TYPE-IDENTIFIER` and `ABSTRACT-SYNTAX` (X.681 annexes A and B), other names for a class (`OTHER-NAME ::= TYPE-IDENTIFIER`), and `INSTANCE OF CLASS`: a SEQUENCE with the tag of EXTERNAL, of `type-id` and `value`, the value of the type an object set gives for `type-id` (`INSTANCE OF OTHER-NAME({KnownNames})`).
* Parameterized types (X.683): `SIGNED{ToBeSigned} ::= SEQUENCE { ... }` is read where it is used (`Certificate ::= SIGNED{TBSCertificate}`), with what is given for its parameters: a type, a value, an object, an object set or a class (`AlgorithmIdentifier{SIGNATURE-ALGORITHM, {SignatureAlgorithms}}`, where the first parameter stands for a class and governs the second).

An information object class describes the rows of a table, an information object is a row, and an object set is the table: in the modules of RFC 5912, the extensions a certificate can have, each with its identifier and the type of its value.

**C#**

```csharp
var pkix = Asn1Schema.Parse(@"
    M DEFINITIONS ::= BEGIN
        EXTENSION ::= CLASS {
            &id        OBJECT IDENTIFIER UNIQUE,
            &ExtnType,
            &Critical  BOOLEAN DEFAULT {TRUE | FALSE}
        } WITH SYNTAX { SYNTAX &ExtnType IDENTIFIED BY &id [CRITICALITY &Critical] }

        ext-KeyUsage EXTENSION ::= { SYNTAX KeyUsage IDENTIFIED BY { 2 5 29 15 } }
        ext-BasicConstraints EXTENSION ::= { SYNTAX BasicConstraints IDENTIFIED BY { 2 5 29 19 } }
        CertExtensions EXTENSION ::= { ext-KeyUsage | ext-BasicConstraints, ... }

        KeyUsage ::= BIT STRING { digitalSignature(0), keyCertSign(5) }
        BasicConstraints ::= SEQUENCE { cA BOOLEAN DEFAULT FALSE, pathLen INTEGER OPTIONAL }
    END");

Asn1Class extension = pkix.GetClass("EXTENSION");
foreach (Asn1ClassField field in extension.Fields)
{
    Console.WriteLine($"{field.Name}: {field.Kind}"); // id: FixedTypeValue, ExtnType: Type, Critical: ValueSet
}
bool unique = extension.GetField("&id")!.IsUnique;    // true: &id identifies the row
```

**JavaScript / TypeScript**

```ts
const pkix = Asn1Schema.parse(`
    M DEFINITIONS ::= BEGIN
        EXTENSION ::= CLASS {
            &id        OBJECT IDENTIFIER UNIQUE,
            &ExtnType,
            &Critical  BOOLEAN DEFAULT {TRUE | FALSE}
        } WITH SYNTAX { SYNTAX &ExtnType IDENTIFIED BY &id [CRITICALITY &Critical] }

        ext-KeyUsage EXTENSION ::= { SYNTAX KeyUsage IDENTIFIED BY { 2 5 29 15 } }
        ext-BasicConstraints EXTENSION ::= { SYNTAX BasicConstraints IDENTIFIED BY { 2 5 29 19 } }
        CertExtensions EXTENSION ::= { ext-KeyUsage | ext-BasicConstraints, ... }

        KeyUsage ::= BIT STRING { digitalSignature(0), keyCertSign(5) }
        BasicConstraints ::= SEQUENCE { cA BOOLEAN DEFAULT FALSE, pathLen INTEGER OPTIONAL }
    END`);

const extension = pkix.getClass("EXTENSION");
for (const field of extension.fields) {
    console.log(`${field.name}: ${Asn1FieldKind[field.kind]}`); // id: FixedTypeValue, ExtnType: Type, Critical: ValueSet
}
const unique = extension.getField("&id").isUnique;    // true: &id identifies the row
```

**Go**

```go
pkix, err := miniber.ParseSchema(`
    M DEFINITIONS ::= BEGIN
        EXTENSION ::= CLASS {
            &id        OBJECT IDENTIFIER UNIQUE,
            &ExtnType,
            &Critical  BOOLEAN DEFAULT {TRUE | FALSE}
        } WITH SYNTAX { SYNTAX &ExtnType IDENTIFIED BY &id [CRITICALITY &Critical] }

        ext-KeyUsage EXTENSION ::= { SYNTAX KeyUsage IDENTIFIED BY { 2 5 29 15 } }
        ext-BasicConstraints EXTENSION ::= { SYNTAX BasicConstraints IDENTIFIED BY { 2 5 29 19 } }
        CertExtensions EXTENSION ::= { ext-KeyUsage | ext-BasicConstraints, ... }

        KeyUsage ::= BIT STRING { digitalSignature(0), keyCertSign(5) }
        BasicConstraints ::= SEQUENCE { cA BOOLEAN DEFAULT FALSE, pathLen INTEGER OPTIONAL }
    END`)

extension, err := pkix.Class("EXTENSION")
for _, field := range extension.Fields {
    fmt.Printf("%s: %s\n", field.Name, field.Kind) // id: FixedTypeValue, ExtnType: Type, Critical: ValueSet
}
unique := extension.Field("&id").IsUnique // true: &id identifies the row
```

**Dart**

```dart
final pkix = Asn1Schema.parse(['''
    M DEFINITIONS ::= BEGIN
        EXTENSION ::= CLASS {
            &id        OBJECT IDENTIFIER UNIQUE,
            &ExtnType,
            &Critical  BOOLEAN DEFAULT {TRUE | FALSE}
        } WITH SYNTAX { SYNTAX &ExtnType IDENTIFIED BY &id [CRITICALITY &Critical] }

        ext-KeyUsage EXTENSION ::= { SYNTAX KeyUsage IDENTIFIED BY { 2 5 29 15 } }
        ext-BasicConstraints EXTENSION ::= { SYNTAX BasicConstraints IDENTIFIED BY { 2 5 29 19 } }
        CertExtensions EXTENSION ::= { ext-KeyUsage | ext-BasicConstraints, ... }

        KeyUsage ::= BIT STRING { digitalSignature(0), keyCertSign(5) }
        BasicConstraints ::= SEQUENCE { cA BOOLEAN DEFAULT FALSE, pathLen INTEGER OPTIONAL }
    END''']);

final extension = pkix.getClass('EXTENSION');
for (final field in extension.fields) {
  print('${field.name}: ${field.kind.label}'); // id: FixedTypeValue, ExtnType: Type, Critical: ValueSet
}
final unique = extension.getField('&id')!.isUnique; // true: &id identifies the row
```

The kind of a field (`Asn1FieldKind`) is `Type` (`&Type`), `FixedTypeValue` (`&id OBJECT IDENTIFIER`), `VariableTypeValue` (`&value &Type`), `ValueSet` (`&Values INTEGER`), `VariableTypeValueSet` (`&Values &Type`), `Object` (`&algorithm ALGORITHM`) or `ObjectSet` (`&Algorithms ALGORITHM`).

An object is read with the `WITH SYNTAX` of its class, or as a list of fields (`{ &id { 2 5 29 15 }, &ExtnType KeyUsage }`) if the class has none. It gives a setting for each field it writes: a type, a value, an object or an object set, as the kind of the field says.

**C#**

```csharp
Asn1Object keyUsage = pkix.GetObject("ext-KeyUsage");
string oid = keyUsage["id"]!.Value!.ObjectIdentifier!;       // "2.5.29.15"
Asn1Type type = keyUsage["ExtnType"]!.Type!.Resolve()!;      // the BIT STRING
bool given = keyUsage["Critical"] != null;                   // false: left out (the DEFAULT of the class is not copied)

Asn1ObjectSet extensions = pkix.GetObjectSet("CertExtensions");
Console.WriteLine(extensions);                               // { ext-KeyUsage | ext-BasicConstraints, ... }
Asn1Object? found = extensions.Find("id", "2.5.29.19");      // ext-BasicConstraints: the row with that identifier
Asn1Type? valueType = found?["ExtnType"]?.Type;              // BasicConstraints: the type of the value of that extension
```

**JavaScript / TypeScript**

```ts
const keyUsage = pkix.getObject("ext-KeyUsage");
const oid = keyUsage.get("id").value.objectIdentifier;       // "2.5.29.15"
const type = keyUsage.get("ExtnType").type.resolve();        // the BIT STRING
const given = keyUsage.get("Critical") !== null;             // false: left out (the DEFAULT of the class is not copied)

const extensions = pkix.getObjectSet("CertExtensions");
console.log(String(extensions));                             // { ext-KeyUsage | ext-BasicConstraints, ... }
const found = extensions.find("id", "2.5.29.19");            // ext-BasicConstraints: the row with that identifier
const valueType = found?.get("ExtnType")?.type;              // BasicConstraints: the type of the value of that extension
```

**Go**

```go
keyUsage, err := pkix.Object("ext-KeyUsage")
oid := keyUsage.Get("id").Value.ObjectIdentifier     // "2.5.29.15"
bitString := keyUsage.Get("ExtnType").Type.Resolve() // the BIT STRING
given := keyUsage.Get("Critical") != nil             // false: left out (the DEFAULT of the class is not copied)

extensions, err := pkix.ObjectSet("CertExtensions")
fmt.Println(extensions)                     // { ext-KeyUsage | ext-BasicConstraints, ... }
found := extensions.Find("id", "2.5.29.19") // ext-BasicConstraints: the row with that identifier
valueType := found.Get("ExtnType").Type     // BasicConstraints: the type of the value of that extension
```

**Dart**

```dart
final keyUsage = pkix.getObject('ext-KeyUsage');
final oid = keyUsage.get('id')!.value!.objectIdentifier; // "2.5.29.15"
final type = keyUsage.get('ExtnType')!.type!.resolve();  // the BIT STRING
final given = keyUsage.get('Critical') != null;          // false: left out (the DEFAULT of the class is not copied)

final extensions = pkix.getObjectSet('CertExtensions');
print(extensions);                                       // { ext-KeyUsage | ext-BasicConstraints, ... }
final found = extensions.find('id', '2.5.29.19');        // ext-BasicConstraints: the row with that identifier
final valueType = found?.get('ExtnType')?.type;          // BasicConstraints: the type of the value of that extension
```

`Objects` of a set has each object once, those of the sets it names included (`{ OtherSet | ext-a }`) and those other objects give for a field (`{ sa-rsa.&smimeCaps | ... }`). Sets are joined with `|` or `UNION`, taken in common with `^` or `INTERSECTION`, taken away with `EXCEPT`, and grouped with parentheses: `{ (All EXCEPT ext-a) ^ Critical }`. `{ ALL EXCEPT ext-a }` is every object of the class that has a name in the modules given, without `ext-a`; such a set is open (`IsExtensible`), because objects that are not known can be met too. Two objects are the same if they have the same value in the `UNIQUE` field of their class. A parameterized object or object set is read where it is used, as a parameterized type is: `Pick{THING:one, THING:Others} THING ::= { one | Others }`, used as `{ Pick{a, {Rest}} }`; `IsExtensible` says whether the set ends with `...`, or is written with `ALL EXCEPT`. Objects and sets can be written in place, inside a set or in a field of another object: their `Name` is null. OBJECT IDENTIFIER and INTEGER values are resolved (`ObjectIdentifier`, `Number`); a value set (`&Critical`) is kept as written.

A parameterized type is not a type by itself (`GetType("SIGNED")` doesn't find it): each use is a reference to the type read with those parameters, named after the parameterized type.

**C#**

```csharp
var signed = Asn1Schema.Parse(@"
    M DEFINITIONS ::= BEGIN
        SIGNED{ToBeSigned} ::= SEQUENCE { toBeSigned ToBeSigned, algorithm OBJECT IDENTIFIER, signature BIT STRING }
        Bounded{INTEGER:max, Element} ::= SEQUENCE SIZE (1..max) OF Element
        Order ::= SIGNED{Bounded{3, UTF8String}}
    END");

Asn1Type order = signed.GetType("Order").Resolve()!;           // the SEQUENCE, with Name "SIGNED"
Asn1Type items = order.Components[0].Type.Resolve()!;          // SEQUENCE OF UTF8String
string? constraint = items.Constraint;                         // "SIZE (1..3)": the value given for max
```

**JavaScript / TypeScript**

```ts
const signed = Asn1Schema.parse(`
    M DEFINITIONS ::= BEGIN
        SIGNED{ToBeSigned} ::= SEQUENCE { toBeSigned ToBeSigned, algorithm OBJECT IDENTIFIER, signature BIT STRING }
        Bounded{INTEGER:max, Element} ::= SEQUENCE SIZE (1..max) OF Element
        Order ::= SIGNED{Bounded{3, UTF8String}}
    END`);

const order = signed.getType("Order").resolve();           // the SEQUENCE, with name "SIGNED"
const items = order.components[0].type.resolve();          // SEQUENCE OF UTF8String
const constraint = items.constraint;                       // "SIZE (1..3)": the value given for max
```

**Go**

```go
signed, err := miniber.ParseSchema(`
    M DEFINITIONS ::= BEGIN
        SIGNED{ToBeSigned} ::= SEQUENCE { toBeSigned ToBeSigned, algorithm OBJECT IDENTIFIER, signature BIT STRING }
        Bounded{INTEGER:max, Element} ::= SEQUENCE SIZE (1..max) OF Element
        Order ::= SIGNED{Bounded{3, UTF8String}}
    END`)

signedOrder, err := signed.Type("Order")
sequence := signedOrder.Resolve()                 // the SEQUENCE, with name "SIGNED"
items := sequence.Components[0].Type.Resolve()    // SEQUENCE OF UTF8String
constraint := items.Constraint                    // "SIZE (1..3)": the value given for max
```

**Dart**

```dart
final signed = Asn1Schema.parse(['''
    M DEFINITIONS ::= BEGIN
        SIGNED{ToBeSigned} ::= SEQUENCE { toBeSigned ToBeSigned, algorithm OBJECT IDENTIFIER, signature BIT STRING }
        Bounded{INTEGER:max, Element} ::= SEQUENCE SIZE (1..max) OF Element
        Order ::= SIGNED{Bounded{3, UTF8String}}
    END''']);

final order = signed.getType('Order').resolve()!;  // the SEQUENCE, with name "SIGNED"
final items = order.components[0].type.resolve()!; // SEQUENCE OF UTF8String
final constraint = items.constraint;               // "SIZE (1..3)": the value given for max
```

The same type is read once for uses that give the same parameters, so a parameterized type can use itself (`List{T} ::= SEQUENCE { head T, tail List{T} OPTIONAL }`). Tags follow the module of the definition; what is given for a parameter is read in the module that gives it. Parameterized types that never stop expanding are refused (`Asn1SchemaException`).

A type written as a field of a class says so: `Asn1Type.ClassField` is the field, `ObjectSet` the object set of its table constraint, `DefinedBy` the component that identifies the object (`@component`), and `Contained` the type of a contents constraint.

Parameterized values and classes are read where they are used too. A parameterized value, `limit{INTEGER:n} INTEGER ::= n`, where a value stands alone: after `::=` and after `DEFAULT` (`count INTEGER DEFAULT limit{7}`); its INTEGER or OBJECT IDENTIFIER value is resolved like that of any other value. A parameterized class, `TYPED{T} ::= CLASS { &id INTEGER UNIQUE, &value T }`, as the class of an object or of an object set: `one TYPED{BOOLEAN} ::= { &id 1, &value TRUE }`. The class is read once for each way it is used, and objects of `TYPED{BOOLEAN}` and of `TYPED{INTEGER}` are of different classes. Without parameters they are not values or classes: `GetValue("limit")` and `GetClass("TYPED")` don't find them. A parameterized value is read inside the braces of an OBJECT IDENTIFIER value too: `{ 1 2 num{7} 8 }`, and first, `{ arc{3} 4 }`, where it can be an OBJECT IDENTIFIER the other components follow. A field of a parameterized class is a type like that of any other class: `TYPED{BOOLEAN}.&id`, `TYPED{BOOLEAN}.&value`.

Sets of values (X.683) are read as well. A parameter that is a set of values of a type, `OneOf{INTEGER:Values} ::= INTEGER (Values)`, takes a set in braces, `OneOf{{1 | 2 | 3}}`: where the parameter is written in a constraint, it stands for the set. A parameterized set of values, `UpTo{INTEGER:max} INTEGER ::= { 1..max }`, is the type with the set as a constraint, read for each use: `UpTo{10}` is `INTEGER (1..10)`. `CheckConstraints` checks both.

A selection type (X.680 30), `number < Pick`, is the type of that alternative of the CHOICE, with its tag and its constraints: a value of `number < Pick` is encoded as the alternative `number` of `Pick` is. `Asn1Type.ReferenceName` is the selection as written, and `Resolve()` gives the type.

`INSTANCE OF` wants an information object class, which can be a parameterized one (`INSTANCE OF TYPED{BOOLEAN}`). The name of a type, or a type written in place (`INSTANCE OF INTEGER`), is an error: `Asn1Schema.Parse` throws `Asn1SchemaException`. A class of a module that is not given is reported, as below.

Not supported, reported in `Asn1Schema.Diagnostics` without failing: MACRO. A `Type{...}` that is not understood, and a field of a class that is not there (`MISSING.&Type`, also in `INSTANCE OF MISSING`) or that is not a type or a value (`CLASS.&Set`, `CLASS.&object.&field`) become `Asn1TypeKind.OpenType`. A table constraint can name more components, which together say which object it is (`{@code, @version}`), and components of an outer type: `{@.id}` is of the innermost SEQUENCE or SET, each dot more goes one level out (`{@..header.kind}`), and without dots the nearest type that has the component is taken (`{@header.kind}`). `Asn1Type.DefinedBy` is the component when it is one alone, of the same type. Also skipped and reported: a class, an object or an object set that is not understood (the message says why), `ALL EXCEPT` in an object set, and object sets of a class that is not there. An object or a set that is named but not available is left out of the set or of the field that names it, and reported. Imports from modules that were not given are reported too: their type references have a null `Target`, and values depending on them have a null `ObjectIdentifier`/`Number`.

**C#**

```csharp
foreach (Asn1Diagnostic d in schema.Diagnostics)
{
    Console.WriteLine(d); // Information object (set) Small is not supported: skipped. (module M, line 2, column 3)
}
```

**JavaScript / TypeScript**

```ts
for (const d of schema.diagnostics) {
    console.log(String(d)); // Information object (set) Small is not supported: skipped. (module M, line 2, column 3)
}
```

**Go**

```go
for _, d := range schema.Diagnostics() {
    fmt.Println(d) // Information object (set) Small is not supported: skipped. (module M, line 2, column 3)
}
```

**Dart**

```dart
for (final d in schema.diagnostics) {
  print(d); // Information object (set) Small is not supported: skipped. (module M, line 2, column 3)
}
```

Syntax errors, unknown types and invalid values throw `Asn1SchemaException`, with module, line and column. So do types or values nested more than 100 levels, and a CHOICE that is one of its own alternatives without a tag in between (`A ::= CHOICE { x A, y INTEGER }`: no data could tell the levels apart):

**C#**

```csharp
Asn1Schema.Parse("M DEFINITIONS ::= BEGIN\n  T ::= SEQUENCE { a Unknown }\nEND");
// Asn1SchemaException: Type Unknown is not defined. (module M, line 2, column 22)
```

**JavaScript / TypeScript**

```ts
Asn1Schema.parse("M DEFINITIONS ::= BEGIN\n  T ::= SEQUENCE { a Unknown }\nEND");
// Asn1SchemaError: Type Unknown is not defined. (module M, line 2, column 22)
```

**Go**

```go
_, err := miniber.ParseSchema("M DEFINITIONS ::= BEGIN\n  T ::= SEQUENCE { a Unknown }\nEND")
// *miniber.SchemaError: Type Unknown is not defined. (module M, line 2, column 22)
```

**Dart**

```dart
Asn1Schema.parse(['M DEFINITIONS ::= BEGIN\n  T ::= SEQUENCE { a Unknown }\nEND']);
// Asn1SchemaException: Type Unknown is not defined. (module M, line 2, column 22)
```

The parser is tested on the modules of RFC 5280 (X.509), RFC 5652 (CMS), RFC 4511 (LDAP), RFC 4120 (Kerberos) and RFC 3416 (SNMP), and on the modules of RFC 5911, RFC 5912 and RFC 6268 (CMS, S/MIME and PKIX written with information objects, parameterized types and table constraints: 34 modules, read together without a diagnostic), which are also given to the generator; with these a certificate and a signed message made by OpenSSL are decoded. These modules are test data only, not part of the package: copy them from [MiniBer.UnitTests/Asn1Modules](https://github.com/spallaro/MiniBer/tree/main/MiniBer.UnitTests/Asn1Modules) or from the RFCs, keeping the notices of their RFCs (see [MiniBer.UnitTests/Asn1Modules/README.md](https://github.com/spallaro/MiniBer/blob/main/MiniBer.UnitTests/Asn1Modules/README.md)).

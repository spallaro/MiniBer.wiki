## .NET

The NuGet package targets .NET 10, 8 and 6, and .NET Framework 4.7.2 and 4.6.2, with no dependencies. The same API is available on all of them.

* **Native AOT** (.NET 8 and 10): the library is marked AOT compatible, and nothing uses reflection, generated classes included. The one exception is `Asn1Element.AsDynamic()`, for the `dynamic` keyword: it is marked as not AOT and not trimming safe, so the compiler warns only where it is called.
  The examples publish as a Native AOT executable that checks its own output: see "Examples and tests".
* **Trimming** (.NET 6 and later): the library is marked trimmable and passes the trim analyzer.
* **Debugging**: the PDBs are embedded in the assemblies, with the sources; from 2.0.3 they also carry Source Link, so a debugger can step into the MiniBer sources on GitHub.

## JavaScript and TypeScript

The npm package is written in TypeScript and published as JavaScript with its type declarations, with no dependencies.

* **Node.js** 22 or later, and **current browsers**: the library uses nothing of Node.js, so the same files run in a page. `MiniBer.Explorer.Web` is one ([MiniBer Explorer](MiniBer-Explorer)).
* **ES modules only**: `import { decode } from "miniber"`. There is no CommonJS build.
* **Bundlers**: the package says it has no side effects, so what a program doesn't import can be left out of its bundle.
* **TypeScript**: the declarations are in the package; nothing else to install. The generated types of [chapter 14](Generated-code) are compiled with strict settings in the tests.
* The `miniber` command (`npx miniber generate`) needs Node.js.

## Go

The Go module is `github.com/spallaro/miniber-go/v4`, with no dependencies beyond the standard library.

* **Go** 1.23 or later, on every system and architecture Go has: nothing of the library is tied to one, and the tests pass on 32 bits too.
* **Goroutines**: nodes, a parsed schema and a `Codec` don't change once made, and can be used by several goroutines at once.
* **Versions**: the `/v4` at the end of the path of the module is the major version, as Go wants it written.
* The `miniber` command (`go run github.com/spallaro/miniber-go/v4/cmd/miniber generate`) needs the Go toolchain.

## Dart

The Dart package is `miniber` of pub.dev, with no dependencies.

* **Dart** 3.5 or later, wherever Dart runs: the virtual machine, programs compiled ahead of time, **Flutter**, and the **web**. The library uses neither `dart:io` nor `dart:mirrors`, and the cases of the shared data are checked compiled to JavaScript too.
* **Numbers on the web**: an `int` is exact up to 53 bits there, so the library gives an `int` only where the value fits on every platform, and a `BigInt` otherwise ([Dart](Dart)).
* The command (`dart run miniber:generate`) needs the Dart SDK; `generateDart` gives the same files from a program, on the web too.

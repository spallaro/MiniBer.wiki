The package targets .NET 10, 8 and 6, and .NET Framework 4.7.2 and 4.6.2, with no dependencies. The same API is available on all of them.

* **Native AOT** (.NET 8 and 10): the library is marked AOT compatible, and nothing uses reflection, generated classes included. The one exception is `Asn1Element.AsDynamic()`, for the `dynamic` keyword: it is marked as not AOT and not trimming safe, so the compiler warns only where it is called.
  The examples publish as a Native AOT executable that checks its own output: see "Examples and tests".
* **Trimming** (.NET 6 and later): the library is marked trimmable and passes the trim analyzer.
* **Debugging**: the PDBs are embedded in the assemblies, with the sources; from 2.0.3 they also carry Source Link, so a debugger can step into the MiniBer sources on GitHub.

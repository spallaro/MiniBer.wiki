## Examples and tests

`MiniBer.Examples` is a console program with one example per chapter of the guide (`dotnet run --project MiniBer.Examples -f net8.0`). Its output is in `MiniBer.Examples/expected-output.txt`: run it with `-- --verify expected-output.txt` to compare, and with `-- --write expected-output.txt` after changing the examples.

`MiniBer.UnitTests` holds the tests (`dotnet test MiniBer.sln`). `InteropTests.cs` holds JSON and XML as another implementation writes them (the forms the test suite of [asn1tools](https://github.com/eerimoq/asn1tools) expects), which MiniBer must read and write the same. They also include tests on altered data (`FuzzTests.cs`): valid data and ASN.1 modules with bytes changed at random, from a fixed seed, must give a value or the documented exception, never another one.

**Native AOT, locally.** The examples publish as a native executable for `net8.0` and `net10.0`; run with `--verify`, the executable checks its own output:

```powershell
$env:PATH += ";C:\Program Files (x86)\Microsoft Visual Studio\Installer"
dotnet publish MiniBer.Examples -c Release -f net8.0 -r win-x64 -o aot
.\aot\MiniBer.Examples.exe --verify MiniBer.Examples\expected-output.txt
```

On Windows the native link step needs the Visual Studio C++ build tools, and `vswhere.exe` on the `PATH` (the first line; a Visual Studio Developer PowerShell already has it). No AOT or trim warning is expected.

Tests and the Native AOT check are run locally, before every release: there is no CI workflow in the repository.

## Building the package

The release notes of the package are `CHANGELOG-NUGET.md`: the versions of the current major version, taken as they are from `CHANGELOG.md`, which has them all (NuGet takes 35,000 characters at most). The two are kept together: a change goes in both, and a test (`ChangelogTests`) fails if they don't say the same.

The package is created by the build (`GeneratePackageOnBuild`): use `dotnet build -c Release`, not `dotnet pack`, which doesn't rebuild the library for each target framework. `AssemblyVersion` follows `Version`, so for a prerelease package set `PackageVersion` (e.g. `-p:PackageVersion=2.0.0-beta.1`).

Published packages are strong-name signed (public key token `cf4485e69f785a73`): the release build passes `SignAssembly=true` and the key, which is not in the repository. `InternalsVisibleTo` for the tests applies only to unsigned builds, so the tests always run against an unsigned build.

Release builds are deterministic and carry Source Link (`Directory.Build.props`): the PDBs, embedded in the assemblies, map every source file to its address on GitHub at the built commit, so a debugger can step into the sources, and two builds of the same commit give the same bytes in any folder. The line endings are part of that output, because the sources are embedded too: `.gitattributes` gives every checkout CRLF, whatever `core.autocrlf` says. Build the package from a clean working copy at a pushed commit, otherwise the Source Link addresses point to sources that are not on GitHub.

## Static analysis

The repository is analyzed with a local SonarQube (project key `MiniBer`), including test coverage. From PowerShell, with an analysis token in `$token`:

```powershell
dotnet-sonarscanner begin /k:"MiniBer" /n:"MiniBer" /d:sonar.host.url="http://localhost:9000" /d:sonar.token="$token" /d:sonar.cs.vscoveragexml.reportsPaths="MiniBer.UnitTests/bin/**/TestResults/coverage.xml" /d:sonar.javascript.lcov.reportPaths="MiniBer.Js/lcov.info" /d:sonar.coverage.exclusions="MiniBer.Examples/**,MiniBer.Explorer/**,MiniBer.Js/test/**"
dotnet build MiniBer.sln --no-incremental
dotnet test MiniBer.sln --no-build -- --coverage --coverage-output-format xml --coverage-output coverage.xml
dotnet-sonarscanner end /d:sonar.token="$token"
```

`MiniBer.Examples` is left out of the coverage: it is a demo program, run by hand, not code under test. So is `MiniBer.Explorer`: what it does without a window is tested (`ExplorerTests.cs`), but those sources are compiled into the test assembly, which the coverage does not measure.

The coverage of `MiniBer.Js` comes from its own tests: run `npm run coverage` in that folder first, which writes `MiniBer.Js/lcov.info` (it needs Node.js 22). The files of the web page of MiniBer Explorer are outside that folder, and are written in it with a path that starts with `..`, which the analysis does not find: make those paths absolute before the analysis, or the page counts as not covered.

From Git Bash, set `MSYS_NO_PATHCONV=1` first: otherwise arguments like `/k:` are turned into paths.

## JavaScript and TypeScript

In the folder `MiniBer.Js`:

```
npm install
npm test
```

`npm install` gets the TypeScript compiler, the only thing needed to build. `npm test` compiles the sources to `dist` and runs the tests; `npm run build` compiles alone, and `npm run coverage` writes the coverage. The package is what `npm pack --dry-run` lists: `dist`, the `miniber` command, the README and the license.

The generated types are tested by compiling them: the tests write the TypeScript of all the modules of the tests in `test-types/generated`, compile it with strict settings together with `test-types/usage.ts`, a program that uses the types and says what each must be, and run it on a certificate and a CMS message.

## Go

In the repository [miniber-go](https://github.com/spallaro/miniber-go):

```
go vet ./...
go test ./...
```

Nothing is needed but Go. `go test -short ./...` leaves out the tests that run the `go` command themselves: those that compile the generated types of all the modules of the tests, and those of the examples of this guide. `internal/gentest` is a package of generated types kept in the repository, with tests that use them and one that fails if they are not what the generator writes now (`go generate ./internal/gentest` writes them again). The decoders, the parser of the modules and the readers of JSON and XML have fuzz tests (`go test -fuzz FuzzDecode .`), whose inputs are in `testdata/fuzz`. `go test -race ./...` runs the tests with the race detector, which is what checks the tests that read the same nodes, schema and codecs from several goroutines; on Windows it needs a C compiler (GCC with mingw-w64) on the `PATH`.

## Dart

In the repository [miniber-dart](https://github.com/spallaro/miniber-dart):

```
dart pub get
dart analyze
dart test
```

`dart pub get` downloads the `test` package, which only the tests use. `test/generated` holds classes generated from three modules, kept in the repository, with tests that use them and one that fails if they are not what the generator writes now. Some tests decode and encode data changed at random: the environment variable `MINIBER_RANDOM` set to a number makes them try that many. `dart run tool/web_check.dart` compiles the checks of the shared data to JavaScript, runs them with Node.js and compares what they give with what the virtual machine gives.

## The same data for the libraries

The libraries are tested on the same data, so that what one makes of some bytes, the others do too.

`MiniBer.UnitTests/TestData/NodeVectors.txt` holds about 1,300 cases, data to decode and nodes to build, each followed by what comes of it: nodes, values, encodings in BER, DER and CER, errors with their messages. `NodeVectorTests.cs` checks the file against the .NET library, and the tests of `MiniBer.Js` against the JavaScript one. After adding cases, the .NET tests write the results again when they run with the environment variable `MINIBER_WRITE_VECTORS` set to the path of the file.

`MiniBer.UnitTests/TestData/SchemaVectors.txt` does the same for the modules: the RFC modules of the tests and some written for the purpose, each followed by what is read in them (types, values, classes, objects, object sets, warnings, errors), and data to decode with them, a certificate and a CMS message among them, each followed by the decoded value or the error, by its encodings and by its JSON and XML forms, read back; then JSON and XML texts to read, valid and not. `SchemaVectorTests.cs` and the tests of `MiniBer.Js` check it; `MINIBER_WRITE_SCHEMA_VECTORS` writes its results again. In JavaScript every value of the file is also turned into a plain value and encoded again, to the same bytes.

The Go repository has a copy of the two files and of the modules in its `testdata`, and the Dart one in its `test/data`, which their tests check the libraries against; a test compares the copies with the files of this repository when the two are cloned side by side.

The examples of this guide are checked as well: those in Go are read from these pages and run by `guide_test.go` of the Go repository, and those in Dart by `test/guide_test.dart` of the Dart repository, in the same way and with the same condition; those in C# are `MiniBer.Examples`, and those in JavaScript and TypeScript are read from these pages and run by `MiniBer.Js/test/guide.test.js`, which checks what their comments say; it needs the wiki cloned beside the repository (or `MINIBER_WIKI` set to its folder), and is skipped without it.

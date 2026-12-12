`MiniBer.Explorer` is a Windows program to look into BER, DER and CER data: it shows what the library reads in them. It is in the repository, not in the package (`dotnet run --project MiniBer.Explorer`; it needs Windows and the .NET 10 SDK).

![MiniBer Explorer](https://raw.githubusercontent.com/spallaro/MiniBer/main/MiniBer.Explorer/screenshot.png)

* **Data.** Open a file (Ctrl+O), drop it on the window, or paste (Ctrl+V): the bytes as they are, or their text in hexadecimal, Base64 or PEM. Ctrl+M adds ASN.1 modules. The File menu lists the files opened last, and F5 reads the data and the modules again from their files: after a change to a module, the value is shown as the new module reads it.
* **Structure.** Without a type, the nodes: tags, lengths and the values of the universal types. With ASN.1 modules and one of their types (the program chooses the first one the data is a value of), the names of the components and the values as the schema reads them: named numbers and bits, times, the types of open types found from their table constraints. The rows are in columns, whatever their depth: name, type, offset, length, value; the columns of the names and of the types are made wider or narrower by dragging their right edge.
* **Bytes.** The data as a hex editor shows it: offsets, sixteen bytes a row in hexadecimal, and the same bytes as characters. The bytes of the selected value are marked in both: tag and length, then contents. A click on a byte selects the value it belongs to.
* **Checks.** Whether the data follows BER, DER or CER, as chosen (BER at the start), whether it is a value of the type, and whether the constraints are met. A value that breaks a constraint is still shown.
* **JSON and XML.** The value written in both, as `ToJson` and `ToXml` give it; the File menu saves them.
* **C#.** The classes that the source generator writes for the modules: those of the module of the chosen type, or of all the modules without a type. 
* **Example C#.** A small program that reads the open data as the chosen type with those classes: what to put in the project, how to decode, the properties of the value, how to encode it again.

  JSON, XML and C# are shown with the colors of their syntax.
* **Copy.** The value of the selected row (Ctrl+C), or its bytes in hexadecimal (Ctrl+Shift+C): with tag and length, or the contents alone.

It starts empty; Help has a sample to open, a small module and a value of it. On the command line it takes the files to open (`.asn` and `.asn1` files as modules, another file as data) and `--type Module.Type`. `--sample` opens the sample, and `--select 7` selects the value that starts at that offset of the data, `--tab C#` shows one of the tabs. `--about` opens the About window. `--screenshot picture.png` saves the window as a picture and ends, and `--theme light` or `--theme dark` chooses the colors: the picture above is made this way.

## MiniBer Explorer for the web

`MiniBer.Explorer.Web` is the same program as a web page, made with MiniBer for JavaScript: it runs in the browser, on any system, and what is opened in it is read there and sent nowhere. It has the data (a file, a drop, or pasted text in hexadecimal, Base64 or PEM), the ASN.1 modules and the choice of the type, the structure, the bytes, the checks, JSON and XML; in place of the C# classes and of the C# example, the TypeScript types that `miniber generate` writes for the modules and a TypeScript program that reads the open data with them. It has no menu, no list of recent files and no colors of the syntax.

It is a page, a style sheet and two scripts, without dependencies and with nothing to build. To see it from the repository, compile the library (`npm install` and `npm run build` in `MiniBer.Js`), serve the folder of the repository with any web server, and open `MiniBer.Explorer.Web/index.html`; `?sample` after the address opens the sample. To put it on a web server, `node MiniBer.Explorer.Web/publish.mjs <folder>` writes the page and the library in a folder that is complete in itself. What the page shows is made by `document.js`, which the tests of `MiniBer.Js` check (`test/explorer.test.js`).

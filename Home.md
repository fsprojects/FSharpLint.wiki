FSharpLint is a lint tool for F#. It can be ran either as a Visual Studio extension or as a console application.

> The term [lint] is now applied generically to tools that flag suspicious usage in software written in any computer language - [_Wikipedia_](http://en.wikipedia.org/wiki/Lint_(software))

Using a `.fsproj` (F# project) file the tool will analyse all of the F# implementation files in a project looking for code that breaks a set of rules governing the style of the code. Examples of rules: lambda functions must be less than 6 lines long, class member identifiers must be PascalCase. The rules belong to an _analyser_ which essentially is a collection of related rules.

###Wiki Index

* [Visual Studio Extension](https://github.com/duckmatt/FSharpLint/wiki/Visual-Studio-Extension)
* [Console Application](https://github.com/duckmatt/FSharpLint/wiki/Console-Application)
* [Configuration](https://github.com/duckmatt/FSharpLint/wiki/Configuration)
* [Analysers](https://github.com/duckmatt/FSharpLint/wiki/Analysers)
FSharpLint is a lint tool for F#. 

> The term [lint] is now applied generically to tools that flag suspicious usage in software written in any computer language - [_Wikipedia_](http://en.wikipedia.org/wiki/Lint_(software))

Using a .fsproj (F# project) file the tool will analyse all of the F# implementation files in a project looking for code that breaks a set of rules governing the style of the code. Some examples of rules would be rules stating the maximum length of lambda functions, or that class member identifiers should be PascalCase.

Rules belong to an analyser which essentially is a collection of related rules.

###Wiki Index

* [Visual Studio Extension]()
* [Console Application]()
* [Configuration]()
* [Analysers]()
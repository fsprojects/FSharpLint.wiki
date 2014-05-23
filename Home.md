FSharpLint is a lint tool for F#. It can be ran either as a Visual Studio extension or as a console application.

> The term [lint] is now applied generically to tools that flag suspicious usage in software written in any computer language - [_Wikipedia_](http://en.wikipedia.org/wiki/Lint_(software))

Using a `.fsproj` (F# project) file the tool will analyse all of the F# implementation files in a project looking for code that breaks a set of rules governing the style of the code. Examples of rules: lambda functions must be less than 6 lines long, class member identifiers must be PascalCase. 

####Running The Tool

The tool can be run from either the command line or inside of Visual Studio 2012. 

* [Using the command line tool](https://github.com/duckmatt/FSharpLint/wiki/Console-Application).
* [Using the Visual Studio 2012 extension](https://github.com/duckmatt/FSharpLint/wiki/Visual-Studio-Extension).

Information on building the applications can be found in the project's [README](https://github.com/duckmatt/FSharpLint/blob/master/README.md).

####Analysers and Rules

Analysers are essentially a collection of related rules, the reason for the need of collections of related rules rather than just one great set of rules is that it allows for easy configuration of multiple rules. For example turning off any xml documentation rules can be done with a few lines of xml rather than hundreds. A list of analysers and descriptions of their rules can be found [here](https://github.com/duckmatt/FSharpLint/wiki/Analysers).

####Configuration Files

Configuration of the tool is done using xml with a purposely similar structure to [StyleCop](http://stylecop.codeplex.com/). Configuration files must have the extension: `.FSharpLint`. A single xml file containing the default configuration for all rules is [included inside of the software](https://github.com/duckmatt/FSharpLint/blob/master/src/FSharpLint.Framework/DefaultConfiguration.FSharpLint), these rules can then be overridden by creating new files in the directories of projects to be analysed (should be in the same directory as the .fsproj files). The rules are overridden by redefining any properties of an analyser/rule that you want to override, for example if you wanted to turn off the function reimplmentation analyser which has the default configuration of:

    <Analyser AnalyserId="FSharpLint.FunctionReimplementation">
      <Rules />
      <AnalyserSettings>
        <Property name="Enabled">True</Property>
      </AnalyserSettings>
    </Analyser>

To override to turn off you'd set enabled to false in your own configuration file as follows:

    <Analyser AnalyserId="FSharpLint.FunctionReimplementation">
      <Rules />
      <AnalyserSettings>
        <Property name="Enabled">False</Property>
      </AnalyserSettings>
    </Analyser>

For more information on configuration files see [here](https://github.com/duckmatt/FSharpLint/wiki/Configuration).

###Wiki Index

* [Visual Studio Extension](https://github.com/duckmatt/FSharpLint/wiki/Visual-Studio-Extension)
* [Console Application](https://github.com/duckmatt/FSharpLint/wiki/Console-Application)
* [Configuration](https://github.com/duckmatt/FSharpLint/wiki/Configuration)
* [Analysers](https://github.com/duckmatt/FSharpLint/wiki/Analysers)
* [Hints](https://github.com/duckmatt/FSharpLint/wiki/Hints)
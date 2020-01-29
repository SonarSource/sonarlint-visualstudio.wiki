# Supported IDEs

See https://www.sonarlint.org/ for information about the currently supported IDEs, and also for details of which languages are supported in which IDEs.

# Unsupported IDEs

SonarLint is not currently available for `Rider` or `Visual Studio for Mac`. Also, the SonarLint extension for `Visual Studio Code` does not currently support analysing C# code.

However, it is still possible to use the Sonar C# and VB.NET analyzers in those IDEs with a little manual configuration.

## Support for analysing C#/VB.NET in other IDEs
`Rider`, `Visual Studio Code` and `Visual Studio for Mac` all support running Roslyn analyzers that are shipped as NuGet packages. This includes Sonar C# and VB.NET rules.

The NuGet package id for the Sonar C# rules is [SonarAnalyzer.CSharp](https://www.nuget.org/packages/SonarAnalyzer.CSharp/).
The NuGet package id for the Sonar VB.NET rules is [SonarAnalyzer.VisualBasic](https://www.nuget.org/packages/SonarAnalyzer.VisualBasic)

Follow the links below for instructions on how to use NuGet analyzer packages in each of the IDEs:
* Rider - [JetBrains documentation](https://www.jetbrains.com/help/rider/Using_NET_Compiler_Analyzers.html)
* Visual Studio for Mac - [StackOverflow post](https://stackoverflow.com/questions/49693416/visual-studio-for-mac-support-of-roslyn-analyzers)
* Visual Studio Code - [OmniSharp blog post from April 2019](https://www.strathweb.com/2019/04/roslyn-analyzers-in-code-fixes-in-omnisharp-and-vs-code/)




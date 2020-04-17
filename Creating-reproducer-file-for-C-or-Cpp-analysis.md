Starting with version 4.21, it is possible to create a Reproducer file for C/C++ analysis.

If you encounter a problem with C/C++ analysis, please contact us in the [community forum](https://community.sonarsource.com/) and include the Reproducer file. 

## Creating a reproducer file for the Active Document

To create a reproducer, please open Visual Studio's [Command Window](https://docs.microsoft.com/en-us/visualstudio/ide/reference/command-window?view=vs-2019), found under `View` -> `Other Windows` -> `Command Window`.

While you have a C/C++ file open, type in the command window "Analyze.SonarLint.CFamily.CreateReproducer":

[[images/SLVS_CreateReproducer_v4_21.PNG|alt=Create reproducer command]]

You can then view the location of the created reproducer file in the SonarLint Output pane:

[[images/SLVS_CreateReproducer_OutputPane_v4_21.png|alt=Reproducer information in the SonarLint output pane.]]

**Note:** The reproducer file is re-saved each time the command is invoked. Invoking the command will override the previous reproducer file.
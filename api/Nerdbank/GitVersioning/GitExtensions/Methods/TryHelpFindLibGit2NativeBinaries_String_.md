# GitExtensions.TryHelpFindLibGit2NativeBinaries(String) Method
> Assists the operating system in finding the appropriate native libgit2 module.

**Namespace:** Nerdbank.GitVersioning

**Assembly:** NerdBank.GitVersioning (in NerdBank.GitVersioning.dll)
## Syntax
~~~~csharp
public static bool TryHelpFindLibGit2NativeBinaries(string basePath);
~~~~
##### Parameters
*basePath*

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Type: String

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The path to the directory that contains the lib folder.


##### Return Value
Type: Boolean

true if the libgit2 native binaries have been found; false otherwise.


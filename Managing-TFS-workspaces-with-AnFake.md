AnFake stores TFS workspace mappings in a special file called '.workspace'. Here is an example of such file:

```
# AnFake Workspace Definition File
# Mapping '<project-root>: <local-root>' always added automatically

$/Infrastructure/NuGet/2.8: .NuGet
$/Infrastructure/Settings/current/AnFake.settings.json: AnFake.settings.json
```

You CAN use relative or absolute server paths and you MUST use relative local paths. To cloak some file or folder use the following syntax:

```
-ModuleA.vssscc
-$/Server/Path/To/Cloaked/File
```

AnFake supports the following TFS helper commands:

1. __anf-tf Checkout [\<server-path\>] [\<local-path\> [\<workspace-name\>]]__
   
   Creates workspace from '.workspace' file and downloads all items. When download completed solution-level packages are restored via 'NuGet restore' command (this is necessary to get AnFake binaries of appropriate version).

   If \<server-path\> is omitted AnFake tries to get path from clipboard. If \<local-path\> and/or \<workspace-name\> are omitted then AnFake evaluates them on convention basis.

2. __anf-tf GetLatest [\<.workspace-local-path\>]__

   First, downloads the latest version of '.workspace' from source control merging local non-committed changes if any. Then updates your workspace according to '.workspace' file and gets latest version of all items. 

   If \<.workspace-local-path\> is omitted then current directory is used.

3. __anf-tf GetSpecific \<version-spec\> [\<.workspace-local-path\>]__

   First, downloads the specific version of '.workspace' from source control merging local non-committed changes if any. Then updates your workspace according to '.workspace' file and gets specified version of all items. 

   The \<version-spec\> is TFS-style version specification, e.g. C10000. If \<.workspace-local-path\> is omitted then current directory is used.

You can run these commands from Visual Studio TOOLS menu.

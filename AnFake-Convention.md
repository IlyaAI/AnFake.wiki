### Source Control Structure ###
AnFake supposes you TFS source control organized with a following way:
```
$/ProductA
    /ModuleA
        /dev
        /releases
            /1.0.0
    /ModuleB
        /dev
$/ProductB
    /dev
    /features
        /new-feature
    /releases
        /1.0.0
        /2.0.0
$/Infrastructure
    /NuGet
        /2.8
    /AnFake
        /0.9
    /Settings
        /current
```
"$/Infrastructure/Settings" intended for configuration/settings files related to whole build infrastructure but not particular product/module. The examples of infrastructure settings are: URL of internal NuGet package server; NuGet access key for package publishing; DB connection string for report publishing and so on.

### Local Structure ###
Products and modules are supposed to be checked out locally as:
```
\Projects
    \ModuleA
        \dev
        \1.0.0
    \ProductB
        \dev
        \new-feature
```
As you can see there is no local "releases" and "features" sub-folders. This is because developer normally works with a limited set of products, modules, branches and therefore there is no reason to repeat locally entire complex structure of source control.

Take a closer look at local "\Projects\ModuleA\dev":
```
\dev
    \.AnFake
        AnFake.exe
        ...
    \.NuGet
        NuGet.exe
        ...
    \ModuleA.Component1
        ModuleA.Component1.csproj
        ...
    .workspace
    AnFake.settings.json
    build.fsx
    ModuleA.sln
```
Really, it is assembled from several source control folders with a help of TFS mappings:
```
$/ProductA/ModuleA/dev: \Projects\ModuleA\dev
$/Infrastructure/AnFake/0.9: \Projects\ModuleA\dev\.AnFake
$/Infrastructure/Settings/current/AnFake.settings.json: \Projects\ModuleA\dev\AnFake.settings.json
$/Infrastructure/NuGet/2.8: \Projects\ModuleA\dev\.NuGet
```
A few words about non-obvious files:
* .workspace - TFS workspace definition file; contains all mappings as described above
* build.fsx - build definition script on F# (or build.csx on C#)
* AnFake.settings.json - infrastructure settings as described above

### FAQs ###
Q. Why AnFake binaries in source control?

Q. Why special location for infrastructure settings?
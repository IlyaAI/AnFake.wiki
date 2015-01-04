The primary goal of AnFake project is to provide replacement for Microsoft 'Build Process Template' therefore all following manual will be focused on AnFake + Microsoft Team Foundation usage scenario.

To make life simpler AnFake involves convention based approach. So before you continue reading you should take acquaintance with [AnFake expectations](#anfake-convention).
 
Now pick an appropriate use-case:

1. [I've never heard about AnFake before](#ive-never-heard-about-anfake-before)
1. [I need to work with solution which uses AnFake](#i-need-to-work-with-solution-which-uses-anfake)
1. [I need to use AnFake in existing solution](#i-need-to-use-anfake-in-existing-solution)

### AnFake Convention ###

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

FAQs

Q. Why AnFake binaries in source control?

Q. Why special location for infrastructure settings?

### I've never heard about AnFake before ###

1. Install AnFake package
   ```
nuget install AnFake -o \Projects
   ```
   Supposing "\Projects" is your project's home. AnFake isn't a regular NuGet package so it should not be installed in some project/solution.

2. Install AnFakeTemplate.xaml
   ```
anf-tf InstallTemplate "Tfs.Uri=" "AnFake.TfsPath=$/Infrastructure" "AnFake.SettingsTfsPath=$/Infrastructure/Settings"
   ```
3. Open Visual Studio, review and check-in all pending changes under "AnFake.Install.x.y" workspace (where x.y is AnFake version)

4. Prepare solution for AnFake usage
   ```
cd \Projects\...
anf-tf GetStarted
   ```
5. Go back to Visual Studio and check-in changes under ??? workspace

6. Create build definition based on AnFakeTemplate

   1. In Visual Studio open 'Team Explorer' pick Home > Builds > New Build Definition
   1. On Process tab click New
   1. Select AnFakeTemplate.xaml and click ok
   1. (TODO: set up other build parameters)

### I need to work with solution which uses AnFake ###

### I need to use AnFake in existing solution ###
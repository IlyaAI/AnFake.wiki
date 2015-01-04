The primary goal of AnFake project is to provide replacement for Microsoft 'Build Process Template' therefore all following manual will be focused on AnFake + Microsoft Team Foundation usage scenario.

To make life simpler AnFake involves convention based approach. So before you continue reading you should take acquaintance with [[AnFake expectations|AnFake-Convention]].
 
Then pick an appropriate use-case:

1. [I've never heard about AnFake before](#ive-never-heard-about-anfake-before)
1. [I need to work with solution which uses AnFake](#i-need-to-work-with-solution-which-uses-anfake)
1. [I need to use AnFake in existing solution](#i-need-to-use-anfake-in-existing-solution)

### I've never heard about AnFake before ###

1. Install AnFake package
   ```
nuget install AnFake -o \Projects
set PATH=%PATH%;\Projects\AnFake.x.y
   ```
   where x.y is AnFake version

2. Install AnFakeTemplate.xaml
   ```
anf-tf InstallTemplate "Tfs.Uri=https://my-tfs/collection"
   ```
   where _https://my-tfs/collection_ is you TFS connection URI

3. Open Visual Studio, review and check-in all pending changes under "AnFake.Install.x.y" workspace (where x.y is AnFake version).

   Pending changes will include:

   * AnFakeTemplate.xaml -> $/TeamProject/BuildTemplates
   * AnFake.Integration.Tfs2012.dll -> $/TeamProject/BuildTemplates/CustomActivities
   * other AnFake binaries -> $/TeamProject/Infrastructure/AnFake/x.y

4. Prepare product/module for AnFake usage
   ```
cd \Projects\ModuleA
anf-tf GetStarted
   ```
5. Go back to Visual Studio and check-in changes under workspace which you use for "ModuleA"

6. Create build definition based on AnFakeTemplate.xaml

   1. In Visual Studio open 'Team Explorer' pick Home > Builds > New Build Definition
   1. On Process tab click New
   1. Select AnFakeTemplate.xaml and click ok
   1. (TODO: set up other build parameters)

### I need to work with solution which uses AnFake ###

### I need to use AnFake in existing solution ###
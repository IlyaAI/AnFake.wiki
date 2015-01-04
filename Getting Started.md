The primary goal of AnFake project is to provide replacement for Microsoft 'Build Process Template' therefore all following manual will be focused on AnFake + Microsoft Team Foundation usage scenario.

To make life simpler AnFake involves convention based approach. So before you continue reading you should take acquaintance with [[AnFake expectations|AnFake-Convention]].
 
Now pick an appropriate use-case:

1. [I've never heard about AnFake before](#ive-never-heard-about-anfake-before)
1. [I need to work with solution which uses AnFake](#i-need-to-work-with-solution-which-uses-anfake)
1. [I need to use AnFake in existing solution](#i-need-to-use-anfake-in-existing-solution)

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
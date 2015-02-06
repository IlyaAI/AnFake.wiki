1. Install AnFake (if you didn't do this yet)
   
   1. TODO: unzip from here
   1. [[Setup AnFake as external tool in Visual Studio]]

2. Prepare product/module for AnFake usage

   1. `C:\Projects\AnFake\anf-tf GetStarted "C:\Projects\ModuleA\dev"`
   
   2. If you do this for a _first time_ then you will be prompted for AnFake.TfsPath and AnFake.TfsSettingsPath
      * AnFake.TfsPath > $/Infrastructure
      * AnFake.TfsSettingsPath > $/Infrastructure/Settings/current
   
   3. In Visual Studio check-in pending changes under workspace which you use for ModuleA.

      Pending changes should include:

      * [+] $/Infrastructure/AnFake/x.y/AnFake.exe
      * [+] $/Infrastructure/AnFake/x.y/AnFake.Core.dll
      * [+] $/Infrastructure/AnFake/x.y/...
      * [+] $/Infrastructure/Settings/current/AnFake.settings.json
      * [+] $/TeamProject/ProductA/ModuleA/dev/.workspace
      * [+] $/TeamProject/ProductA/ModuleA/dev/build.fsx

   4. Now you might be able to compile and run MsTest-s of ModuleA:
      ```
C:\Projects\ModuleA\dev>anf Build
      ```

3. Create build definition based on AnFakeTemplate.xaml

   1. In Visual Studio open 'Team Explorer' pick 'Home' > 'Builds' > 'New Build Definition'

   2. Pick 'Source settings' in left pane and remove all mappings except '$/TeamProject/ProductA/ModuleA/dev: $(SourceDir)'. AnFakeTemplate automatically creates all necessary mappings from '$/TeamProject/ProductA/ModuleA/dev/.workspace' file.

   3. Pick 'Process' in left pane, then click 'Show details' in 'Build process template' section.

   4. From 'Build process file' combo box select 'AnFakeTemplate.v1.xaml'.

      If do this for a _first time_ then you need to click 'New' button and enter '$/TeamProject/BuildProcessTemplates/AnFakeTemplate.v1.xaml' into 'Version control path' field, then click 'OK'. After that AnFakeTemplate.v1.xaml appears in combo box.

   5. Fill out other desired build definition parameters (drop folder, agent tags, cleaning option and logging verbosity) as you do normally.

   6. Save changes.

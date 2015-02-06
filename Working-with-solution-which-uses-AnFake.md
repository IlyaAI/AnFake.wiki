1. Install AnFake (if you didn't do this yet)
   
   1. `nuget install AnFake -OutputDirectory C:\Projects -ExcludeVersion`
   1. [[Setup AnFake as external tool in Visual Studio|1.5.-Setup-AnFake-as-external-tool-in-Visual-Studio]]

2. Check-out module/product

   1. Open 'Source Control Explorer' in Visual Studio.
   1. In left pane select your module/product's branch. E.g. '$/TeamProject/ProductA/ModuleA/dev'.
   1. Click on top line 'Source location' (full TFS path will be highlighted) and pick from context menu 'Copy' (great thanks to MS, Ctrl+C not working here!).
   1. Pick 'TOOLS' > 'AnFake Checkout Workspace'.
   1. If you do this for a _first time_ then you will be prompted for TFS connection URI.
   1. AnFake reads TFS path from clipboard and offers convention based destination folder and workspace name; confirm them by pressing Enter. E.g. if checking out '$/TeamProject/ProductA/ModuleA/dev' branch then destination folder will be 'C:\Projects\ModuleA\dev' and workspace name will be 'ModuleA.dev'.
   1. Wait while AnFake creates workspace for you and downloads all necessary items.

   AnFake uses '.workspace' file to create mappings. This file should be located in your branch root folder. E.g. '$/TeamProject/ProductA/ModuleA/dev/.workspace'.

3. Build with AnFake
   ```
cd C:\Projects\ModuleA\dev
anf Build
   ```
1. TODO: unzip from here

2. Check-in AnFakeTemplate.xaml

   1. `C:\Projects\AnFake\anf-tf InstallXaml "$/TeamProject/BuildProcessTemplates" ["$/TeamProject/BuildProcessTemplates/CustomActivities"] "Tfs.Uri=https://tfs/collection"`

      where _https://tfs/collection_ is you TFS connection URI;

      if 2nd parameter is omitted it will be evaluated as 1st parameter appended with '/CustomActivities';

      Tfs.Uri is stored in user's settings and will be used for further TFS access.

   2. Open Visual Studio, review and check-in all pending changes under 'AnFake.Xaml.yyyymmdd.hhmmss' workspace (where yyyymmdd.hhmmss is current date-time).

      Pending changes should include:

      * [+] $/TeamProject/BuildProcessTemplates/AnFakeTemplate.xaml
      * [+] $/TeamProject/BuildProcessTemplates/CustomActivities/AnFake.Integration.Tfs2012.dll

      After successful check-in you might remove this workspace and appropriate local folder.

3. [[Start using AnFake in your product/module|1.4.-I-need-to-start-using-AnFake-in-my-module]]

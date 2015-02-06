AnFake stores TFS workspace mappings in a special file called '.workspace'. Here is an example of such file:

```
# AnFake Workspace Definition File
# Mapping '<project-root>: <local-root>' always added automatically

$/Infrastructure/AnFake/0.9: .AnFake
$/Infrastructure/AnFake/0.9/anf.cmd: anf.cmd
$/Infrastructure/Settings/current/AnFake.settings.json: AnFake.settings.json
```

You CAN use relative or absolute server paths and you MUST use relative local paths. To cloak some file or folder use the following syntax:

```
-ModuleA.vssscc
-$/Server/Path/To/Cloaked/File
```

AnFake supports the following TFS helper commands:

1. __anf-tf Checkout [\<server-path\>] [\<local-path\> [\<workspace-name\>]]__
   
   Creates workspace from '.workspace' file and downloads all items.

2. __anf-tf Sync <.workspace-local-path>__

   Updates your workspace according to last version of '.workspace' file from source control and gets latest version of items.

3. __anf-tf SyncLocal <.workspace-local-path>__

   Updates your workspace according to current local '.workspace' file and gets latest version of items from source control.

If you followed [[Setup AnFake as external tool in Visual Studio]] instructions then you can run these commands just from Visual Studio.

1. To checkout workspace copy to clipboard TFS path and pick 'TOOLS' > 'AnFake Checkout Workspace', check offered by AnFake local path and workspace name and press Enter to confirm.
1. To update mappings using '.workspace' file from source control open '.workspace' from your solution in Visual Studio and pick 'TOOLS' > 'AnFake Sync Workspace'.
1. To update mappings using your local '.workspace' file open '.workspace' from your solution in Visual Studio and pick 'TOOLS' > 'AnFake SyncLocal Workspace'.
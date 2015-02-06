1. Open Visual Studio and pick 'TOOLS' > 'External Tools...'

2. Click 'Add' and fill out:
   * __Title:__ AnFake Check&out Workspace
   * __Command__: C:\Projects\AnFake\anf-tf.cmd
   * __Arguments__: Checkout
   * __Initial directory__: C:\Projects
   * __Close on exit__: no

3. Click 'Add' and fill out:
   * __Title:__ AnFake &Sync Workspace
   * __Command__: C:\Projects\AnFake\anf-tf.cmd
   * __Arguments__: Sync $(ItemPath)
   * __Initial directory__: C:\Projects
   * __Close on exit__: no

4. Click 'Add' and fill out:
   * __Title:__ AnFake Sync &Local Workspace
   * __Command__: C:\Projects\AnFake\anf-tf.cmd
   * __Arguments__: SyncLocal $(ItemPath)
   * __Initial directory__: C:\Projects
   * __Close on exit__: no

5. Click 'OK'

See also: 

* [[Managing TFS workspaces with AnFake|1.6.-Managing-TFS-workspaces-with-AnFake]]

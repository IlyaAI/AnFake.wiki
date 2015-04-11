
|F#/C# Statement|Description|
|---|---|
|`let myPath = ~~"my/path"`<br/>`var myPath = "my/path".AsPath();`|Creates FileSystemPath object from string.<br/>Either slash or back slash separators allowed but slash is preferred.<br/>Relative paths are evaluated against build script location.|
|`let mySubPath = myPath / "sub"`<br/>`var mySubPath = myPath / "sub";`|Operator / combines parts of path.<br/>First operand must be FileSystemPath object second might be either FileSystemPath too or String.|
|`let wellknownPath = ~~"[ProgramFiles]/MyApp"`<br/>`var wellknownPath = "[ProgramFiles]/MyApp".AsPath();`|[xxx] expanded into wellknown path. For possible values see System.Environment.SpecialFolder.|
|`let myFiles = !!"path/*"`<br/>`var myFiles = "path/*".AsFileSet();`|Creates FileSet object from string: all files from 'path' folder (w/o recursion).|
|`let myFiles = !!"path/**/*"`<br/>`var myFiles = "path/**/*".AsFileSet();`|All files from 'path' folder and all its sub-folders.|
|`let myFiles = !!"folder-*/*.txt"`<br/>`var myFiles = "folder-*/*.txt".AsFileSet();`|All .txt files from folders which start from 'folder-'.|
|`let myFiles = !!"*" - "*.tmp"`<br/>`var myFiles = "*".AsFileSet() - "*.tmp";`|All files except .tmp files.|
|`let myFiles = !!"*.exe" + "*.dll"`<br/>`var myFiles = "*.exe".AsFileSet() + "*.dll";`|All .exe and .dll files.|
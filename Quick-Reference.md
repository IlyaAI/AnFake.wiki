[File System Path](#file-system-paths)

[File Sets](#file-sets)

(to be continued)

### File System Paths

```fsharp
let myPath = ~~"my/path"
```
```csharp
var myPath = "my/path".AsPath();
```
Creates FileSystemPath object from string. Either / (slash) or \ (back slash) separators allowed but slash is preferred. Relative paths are evaluated against build script location.

```fsharp
let mySubPath = myPath / "sub"
```
```csharp
var mySubPath = myPath / "sub";
```
Operator / combines parts of path. First operand must be FileSystemPath object second might be either FileSystemPath too or String.

```fsharp
let wellknownPath = ~~"[ProgramFiles]/MyApp"
```
```csharp
var wellknownPath = "[ProgramFiles]/MyApp".AsPath();
```
[ProgramFiles] expanded into wellknown path. For possible values see System.Environment.SpecialFolder.

### File Sets

```fsharp
let myFiles = !!"path/*"
```
```csharp
var myFiles = "path/*".AsFileSet();
```
Creates FileSet object from string: all files from 'path' folder (w/o recursion).

```fsharp
let myFiles = !!"path/**/*"
```
```csharp
var myFiles = "path/**/*".AsFileSet();
```
All files from 'path' folder and all its sub-folders.

```fsharp
let myFiles = !!"folder-*/*.txt"
```
```csharp
var myFiles = "folder-*/*.txt".AsFileSet();
```
All .txt files from folders which start from 'folder-'.

```fsharp
let myFiles = !!"*" - "*.tmp"
```
```csharp
var myFiles = "*".AsFileSet() - "*.tmp";
```
All files except .tmp files.

```fsharp
let myFiles = !!"*.exe" + "*.dll"
```
```csharp
var myFiles = "*.exe".AsFileSet() + "*.dll";
```
All .exe and .dll files.

```fsharp
let myFiles = !!"bin/*.exe" + "bin/*.dll" + "plugins/*.dll"
Files.Copy(myFiles, ~~"target")
```
```csharp
var myFiles = "bin/*.exe".AsFileSet() + "bin/*.dll" + "plugins/*.dll";
Files.Copy(myFiles, "target".AsPath());
```
Copies all .exe and .dll files from 'bin' folder to 'target/bin' folder and all .dll files from 'plugins' folder to 'target/plugins'.

```fsharp
let myFiles = ~~"*/bin/Release" % "*.exe" + "*.dll"
Files.Copy(myFiles, ~~"target")
```
```csharp
var myFiles = "*/bin/Release".AsPath() % *.exe" + "*.dll";
Files.Copy(myFiles, "target".AsPath());
```
Copies all .exe and .dll files from all project's 'bin/Release' folders to 'target' (no sub-folders are created!). Operator % creates file set relative to folder passed as first operand.

A several months ago I faced with necessity to customize build process in Team Build. Microsoft offers visual workflow designer for this purpose. 

<workflow screen shot>

IMHO this is the worst way from all which I can imagine! As for developer it’s much much easier for me to work with some kind of script and I started looking for such alternative. 

[FAKE](http://fsharp.github.io/FAKE) (F# Make) looked very promising. Unfortunately FAKE didn’t provide TFS integration out of box. I tried to extend it and encountered some conceptual problems (you could read more details [[here|Prehistory]]). But idea itself was great and I decided to write my own implementation – AnFake (Another F# Make).

First we should [[set-up AnFake|Getting-Started]] (installation a bit tricky now but I’m planning to improve this aspect).

Then we could define build steps using F# script (actually, C# also supported but has a little more verbose syntax). Below the trivial example which compiles and runs unit-tests:
```fsharp
let out = ~~".out"               // ~~ operator converts string to FileSystemPath object
let productOut = out / "product" // FileSystemPath objects can be combined with operator /
let testsOut = out / "tests"
let tests = !!"*/*.Test.csproj"  // !! operator creates FileSet object from wildcarded path
let product = 
    !!"*/*.csproj"
    - tests                      // - operator excludes files from FileSet

// defining target 'Compile'
"Compile" => (fun _ ->
    MsBuild.BuildRelease(product, productOut) // run MSBuild for product projects
    MsBuild.BuildRelease(tests, testsOut)     // run MSBuild for test projects
)

"Test" => (fun _ -> 
    // run VSTest.Console on all *.Test.dll files from testsOut folder
    VsTest.Run(testsOut % "*.Test.dll")
)

"Build" <== ["Compile"; "Test"]     // 'Build' consists of 'Compile' and 'Test'
```
A bit more complex example which looks up a last good build, takes its output, runs performance test, puts result into database, calculate statistical threshold on the basis of last 5 measurements and checks new result against this threshold:
```fsharp
// example here
```
Of course, AnFake is built by itself – take a look on real-life example of [build.fsx](/IlyaAI/AnFake/blob/master/build.fsx)
To run ‘build.fsx’ in Team Build AnFake provides special build process template ‘AnFakeTemplate.xaml’ which downloads sources then delegates to AnFake runtime.

<screen shot of TFS build report>

Now all customizations are made in script file and tracked by source control which makes build definitions much more maintainable. Right now we are actively using AnFake in our build environment and I think it might be useful for other teams who work with TFS. If you’ve read to the end, please spend one minute more and answer just a couple of [questions](). This helps me to estimate interest to such tool. 

Thank you.

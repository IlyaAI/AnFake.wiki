# AnFake = Another F# Make

AnFake provides alternative to TFS build process templates. 
Using AnFake you can define your build steps with F# or C# script instead of XAML. 
TFS 2012 and 2013 is supported out-of-box.

## How Is This Look Like?

Lets look at a Demo solution:
```
\Demo
  \Demo.App
  \Demo.Lib
  \Demo.Lib.Test
  - Demo.sln
  - build.fsx      
```

The build.fsx defines build steps:
```
// TODO: insert example here
```

You can run build either locally...

![AnFake Local Run](https://github.com/IlyaAI/AnFake/blob/assets/Images/ConsoleSample.png)

...or on Team Build server

![AnFake Team Build Run](https://github.com/IlyaAI/AnFake/blob/assets/Images/TeamBuildSample.png)

### Benefits

* build.fsx is under version control and will be branched with a solution (this is especially important when build steps change from branch to branch);
* it's possible to test build locally before commit;
* for most developers it is easier to edit script (in usual editor with IntelliSense working!) instead of build process template;
* it's significantly easy to debug local script than build workflow on remote machine.
 
See also:

[[Getting Started]]
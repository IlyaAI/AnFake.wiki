# AnFake = Another F# Make

AnFake provides alternative to TFS build process templates. 
Using AnFake you can define your build with F#/C# script instead of XAML. 
Integration with TFS 2012 and 2013 is supported out-of-box.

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

// TODO: insert console screenshot

...or on Team Build server

// TODO: insert TFS screenshot

### Benefits

* build.fsx is under version control and will be branched with a solution (this is especially important when build steps changes from branch to branch);
* it's possible to test build locally before commit;
* for most developers it is easier to edit script (in usual editor with IntelliSense working (!)) instead of build process template.
 
## Further Reading

[[Getting Started]]
# Test Runners
The NUnit.Specifications library is expected to work with any test runner supporting the full NUnit 3.x API for a supported target framework.

An important item to consider, the primary test runner engine provided by the NUnit team requires assemblies to reference the NUnit library in order to recognize specifications as NUnit tests.  While a project may reference the NUnit library directly, such references are not preserved in the compiled assembly if the library makes no direct reference to types within the library (e.g. use of the ```TestFixtureAttribute```, the ```Assert``` API, etc.)  To ensure specifications can be properly recognized by all test runners, it is recommended that any project using NUnit.Specifications include the following assembly attribute in Properties\FrameworkInfo.cs:

```C#
using NUnit.Framework;

[assembly: Property("Framework", "NUnit.Specifications")]
```


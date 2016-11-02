By default the approved and received files are named in the following format:

```
{sourceFileDirectory}\{TypeName}.{MethodName}.{approved|received}.{extension}
``` 

The `this.Assent()` method call captures the test class instance (`this`),
method name and source file location.

## Extension
The extension used can be changed:
```
configuration.UsingExtension(".json");
```

## Filename
The naming (ie the directory and filename) can be customised by implementing
`INamer` and configuring it:

```
configuration.WithNamer(new CustomNamer())
```

`INamer.GetName` should return a file path without extension
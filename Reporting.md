The Beyond Compare and KDiff diff tools are supported out of the box. See below how to add your own. If you have time,
please submit a PR with your new reporter.

## Changing The Reporter
The reporter behaviour can also be modified to use something other than 
a diff tool (for example a logger) by implementing `IReporter`:

```
class LogReporter : IReporter
{
	public void Report(string recieved, string approved)
	{
		Log.Warning("Expected {recieved}, Got {approved}", recieved, approved);
	}
}

configuration.UsingReporter(new LogReporter());
```

## Diff Report Customisation
New diff programs can be added or the order thereof changed by
passing a new instance of `DiffReporter`:

```
var programs = new[] {
                    new AnotherDiffProgram()
                }
                .Concat(DiffReporter.DefaultDiffPrograms)
                .ToArray();
var reporter = new DiffReporter(programs);
configuration.UsingReporter(reporter);
```
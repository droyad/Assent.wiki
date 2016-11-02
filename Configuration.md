The behaviour of Assent can be customised by passing a `Configuration` object
to the `Assent` method:

```
var configuration = new Configuration();
this.Assent("String To Assert", configuration);
```

`Configuration` is immutable, so a configuration can be maintained for
a suit of tests, and then customised individual tests. Instance methods
return a new mutated instance of `Configuration`, similar to LINQ methods.
For example:

```
Configuration commongConfiguration = new Configuration()
	.UsingComparer(new CustomComparer());

public void Test1()
{
    var testConfiguration = commongConfiguration.UsingExtension("json");
    this.Assent("String To Assert", testConfiguration);
}

public void Test2()
{
    var testConfiguration = commongConfiguration;
    this.Assent("String To Assert", testConfiguration); // Will use the default extension, not `json`
}
```
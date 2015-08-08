Although SpecK only creates one instance per test suite, it provides instance-per-case behavior when [enabling](Test-Extensions#Enabling) the `ResetInstanceFieldsTestExtension`. Whereas static fields can be used to share state between tests, all instance fields are automatically reset to their default before each test:

```csharp
object Argument;

MySpec()
{
  Specify (x => Argument)
      .Case ("first case", _ => _
           .Given (x => Argument = new object())
           .It ("returns object", x => x.Result.Should().NotBeNull()))
      .Case ("second case", _ => _
           .It ("returns null", x => x.Result.Should().BeNull()));
}
```

In the example, both tests will pass. As first arrangement for both tests `<Reset_Instance_Fields>` will be shown.
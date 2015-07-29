To avoid polluting the action with result assignments, try-catch clauses or stopwatch calls, SpecK automatically saves information about the outcome of tested methods in the test context:

```csharp
// Result
Specify (x => x.Add (3, 4))
    .DefaultCase (_ => _
         .It ("returns 7", x => x.Result.Should().Be(7));

// Exception
Specify (x => x.Throw<InvalidOperationException>())
    .DefaultCase (_ => _
         .ItThrows (typeof (InvalidOperationException));

// Duration
Specify (x => x.LongRunning())
    .DefaultCase (_ => _
         .It ("takes less than 1 minute", x => x.Duration.Should().BeLessThan(TimeSpan.FromMinutes(1)));
```
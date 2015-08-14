SpecK is very context sensitive. For instance, ever `Given` and `It` call knows about 4 different types, that are specific to a certain test case:

| Generic Type   | Introduced through              |
|----------------|---------------------------------|
| `TSubject`     | Generic argument of `Spec<>`    |
| `TResult`      | Result of `Specify` call        |
| `TVars`        | Result of `GivenVars` call      |
| `TSequence`    | Result of `GivenSequences` call |

SpecK itself extends its own language. For instance, `Given` basically requires a description as first parameter. Since sometimes it is just the repetition of the case description, it also declares the following method:

```csharp
public static IArrangeOrAssert<TSubject, TResult, TVars, TSequence> Given<TSubject, TResult, TVars, TSequence> (
    this IArrange<TSubject, TResult, TVars, TSequence> arrange,
    Arrangement<TSubject, TResult, TVars, TSequence> arrangement)
{
  return arrange.Given("<Arrangement>", arrangement);
}
```

Basically, this method only passes through all the generic arguments, but it is a very good introduction into the whole topic of TSLs.

## Show cases

The following sections will briefly explain different show cases where TSLs come in handy:

### Ordered Assertions

The following extension makes use of [FakeItEasy's ordered assertions](https://github.com/FakeItEasy/FakeItEasy/wiki/Ordered-assertions) feature but eliminates the necessity of creating all the required objects by yourself:

```csharp
public static IAssert<TSubject, TResult, TVars, TSequence> ItCallsInOrder<TSubject, TResult, TVars, TSequence> (
    this IAssert<TSubject, TResult, TVars, TSequence> assert,
    string text,
    Assertion<TSubject, TResult, TVars, TSequence> orderedAssertion)
{
  var controller = assert.Get<ITestController<TSubject, TResult, TVars, TSequence>>();
  controller.Wrap<Act>(
      (x, inner) =>
      {
        var scope = Fake.CreateScope();
        x[Key] = scope;
        using (scope)
        {
          inner();
        }
      });
  controller.AddAssertion(
      "calls in order " + text,
      x =>
      {
        var scope = (IFakeScope) x[Key];
        using (scope.OrderedAssertions())
        {
          orderedAssertion(x);
        }
      });
  return assert;
}
```
SpecK is very context sensitive. For instance, ever `Given` and `It` call knows about 4 different types, that are specific to a certain test case:

| Generic Parameter   | Introduced through              |
|---------------------|---------------------------------|
| `TSubject`          | Generic argument of `Spec<>`    |
| `TResult`           | Result of `Specify` call        |
| `TVars`             | Result of `GivenVars` call      |
| `TSequence`         | Result of `GivenSequences` call |

Whenever a generic parameter is not known, like when `Specify` doesn't declare a `Func<T>`, they are substituted with the `Dummy` type.

## Simple Example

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

The following extension introduces a convenient way to use [FakeItEasy's ordered assertions](https://github.com/FakeItEasy/FakeItEasy/wiki/Ordered-assertions) without the necessity of creating a `FakeScope` and wrapping the action and assertions into a `using` clause:

```csharp
public static IAssert<TSubject, TResult, TVars, TSequence> ItCallsInOrder<TSubject, TResult, TVars, TSequence> (
    this IAssert<TSubject, TResult, TVars, TSequence> assert,
    string text,
    Assertion<TSubject, TResult, TVars, TSequence> orderedAssertion)
{
  var controller = assert.GetTestController();
  controller.Replace<Act>(
      (x, originalAction) =>
      {
        var fakeScope = Fake.CreateScope();
        x[Key] = fakeScope;
        using (fakeScope)
        {
          originalAction();
        }
      });
  controller.AddAssertion(
      "calls in order " + text,
      x =>
      {
        var fakeScope = (IFakeScope) x[Key];
        using (fakeScope.OrderedAssertions())
        {
          orderedAssertion(x);
        }
      });
  return assert;
}
```

In the `controller.Replace` statement, the original action declared in the `Specify` call is overwritten. Thus, the extension is required to call the `originalAction` at appropriate time by itself. The `fakeScope` is created and stored in the test context.

In the second statement and call to `controller.AddAssertion` the fake assertion is added. The `fakeScope` is retrieved from the test context, and the action containing the actual assertions (i.e., `A.CallTo` calls) is executed within a `using` block.
> A *test-specific language* (short TSL; named after [domain-specific languages](http://martinfowler.com/bliki/DomainSpecificLanguage.html)) is a language particular for testing a certain subject type and/or result type. It is worth defining that term, because there is currently no other framework which allows to define a DSL for testing purpose, that is so seamlessly integrated into the host language and yet so readable and accurate as DSLs should be.

## Introduction

SpecK is very context sensitive. For instance, every `Given` and `It` call knows about 4 different types, that are specific to a certain test case:

| Generic Parameter   | Introduced through              |
|---------------------|---------------------------------|
| `TSubject`          | Generic argument of `Spec<>`    |
| `TResult`           | Result of `Specify` call        |
| `TVars`             | Result of `GivenVars` call      |
| `TSequence`         | Result of `GivenSequences` call |

Whenever a generic parameter is not known (e.g., when `Specify` doesn't declare a `Func<T>`) they are substituted with the `Dummy` type.

SpecK itself extends its own language. For instance, `Given` normally requires a description as first parameter, but sometimes it is just a repetition of the case description:

```csharp
public static IArrangeOrAssert<TSubject, TResult, TVars, TSequence> Given<TSubject, TResult, TVars, TSequence> (
    this IArrange<TSubject, TResult, TVars, TSequence> arrange,
    Arrangement<TSubject, TResult, TVars, TSequence> arrangement)
{
  return arrange.Given("<Arrangement>", arrangement);
}
```

Basically, this method only passes through all the generic arguments and calls the `Given` method with a common description, but it is a very good example to get familiar with TSLs in SpecK.

## Show cases

Here are some show cases that make clear the power of TSLs:

1. [Ordered Assertions](Creating-TSLs#ordered-assertions)

### Ordered Assertions

The following extension introduces a convenient way to use [FakeItEasy's ordered assertions](https://github.com/FakeItEasy/FakeItEasy/wiki/Ordered-assertions) without the necessity of creating a `FakeScope` and wrapping the action and assertions into a `using` clause:

```csharp
Specify (x => x.DoSomething ())
    .DefaultCase (_ => _
        .ItCallsInOrder ("first and second disposable", x =>
        {
          A.CallTo (() => FirstDisposable.Dispose ()).MustHaveHappened ();
          A.CallTo (() => SecondDisposable.Dispose ()).MustHaveHappened ();
        }));
```

Now if `SecondDisposable` happens to be called before `FirstDisposable`, FakeItEasy will throw an exception as usual.

The implementation is given like this:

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
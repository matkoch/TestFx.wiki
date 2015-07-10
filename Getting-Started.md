This article describes how to start with TestFx.Specifications and how it [improves readability compared to other frameworks](https://github.com/matkoch/TestFx/wiki/Motivation#readability).

## Subject Type

The subject to test is a small variation of the [FizzBuzz problem](https://en.wikipedia.org/wiki/Fizz_buzz):

```csharp
public static class FizzBuzzer
{
  public static string Calculcate (int number)
  {
    var dividebleByThree = number % 3 == 0;
    var dividebleByFive = number % 5 == 0;

    if (dividebleByThree && dividebleByFive)
      return "FizzBuzz";
    if (dividebleByThree)
      return "Fizz";
    if (dividebleByFive)
      return "Buzz";

    return number.ToString ();
  }
}
```

There are four branches the `FizzBuzzer.Calculate` method could exit. Therefore, our test suite should contain four test cases:

- If the number is dividable by 3 and 5, return *FizzBuzz*
- If the number is dividable by 3 only, return *Fizz*
- If the number is dividable by 5 only, return *Buzz*
- Else, return the number as string

## Traditional AAA

Whether you use [NUnit](https://github.com/nunit), [XUnit](https://github.com/xunit/xunit), [MSpec](https://github.com/machine/machine.specifications) or any other test framework, you will mostly end up following the traditional [AAA pattern](http://c2.com/cgi/wiki?ArrangeActAssert). As an example, the test case _Dividable by 3 -> return Fizz_ could look like this:

```csharp
// NUnit
[Test]
public void Calculate_DividableByThree ()
{
  var input = 3;

  var result = FizzBuzzer.Calculcate (input);

  Assert.That (result, Is.EqualTo ("Fizz"));
}

// MSpec
public class when_calculating_with_number_dividable_by_three
{
  static int Number;
  static string Result;

  Establish ctx = () => Number = 3;

  Because of = () => Result = FizzBuzzer.Calculcate (Number);

  It returns_Fizz = () => Result.ShouldBe ("Fizz");
}
```

*For completeness, here are the full test suites for [NUnit](https://gist.github.com/matkoch/4bc3634a4be47d309038) and [MSpec](https://gist.github.com/matkoch/91993304a903551de1aa).*

## Break the Rules

In SpecK the test would look like this:

```csharp
int Number;

FizzBuzzerSpecK() // ctor
{
  Specify (x => FizzBuzzer.Calculate(Number))
      .Case ("Dividable by 3", _ => _
          .Given ("Number is 3", x => Number = 3)
          .It ("returns Fizz", x => x.Result.Should().Be("Fizz")));
}
```

As you see, the test is written as a single statement consisting of fluent calls. Now lets examine it line by line and find its adequate NUnit and MSpec entity:


| Line | Description | In SpecK       | In NUnit               | In MSpec          |
|:----:|-------------|----------------|------------------------|-------------------|
| #1   | Action      | `Specify` call | Second third of method | `Because` field   |
| #2   | TestCase    | `Case` call    | Test method name       | Test class name   |
| #3   | Arrangement | `Given` call   | First third of method  | `Establish` field |
| #4   | Assertion   | `It` call      | Last third of method   | `It` fields       |

At first glance, there is no really benefit; we have all the same constructs, but in a different order, which might cause additional cognitive effort. But how does it look like if we complete the test suite with all outstanding test cases?

```csharp
int Number;

FizzBuzzerSpecK () // ctor
{
  Specify (x => FizzBuzzer.Calculate (Number))
      .DefaultCase (_ => _
          .Given ("Number is 1", x => Number = 1)
          .It ("returns Number", x => x.Result.Should().Be("1")))
      .Case ("Dividable by 3", _ => _
          .Given ("Number is 3", x => Number = 3)
          .It ("returns Fizz", x => x.Result.Should().Be("Fizz"))
      .Case ("Dividable by 5", _ => _
          .Given ("Number is 5", x => Number = 5)
          .It ("returns Buzz", x => x.Result.Should().Be("Buzz"))
      .Case ("Dividable by 3 and 5", _ => _
          .Given ("Number is 15", x => Number = 15)
          .It ("returns FizzBuzz", x => x.Result.Should().Be("FizzBuzz"));
}
```

Lets put beside that this looks a little wordy (which can be solved by using a TDSL), and focus on the constructs used. Thanks to the fluent syntax, we are now able to state the action only once and add multiple test cases to it; each consisting of a declarative name and a set of arrangements and assertions.

### Declaring Class

So far, we only talked about what to write into the constructor of the test suite. There must be of course a special class declaration. Otherwise we wouldn't have our `Specify` entry point. A test suite for a static class is declared as:

```csharp
[Subject (typeof (FizzBuzzer), "Calculate")]
public class FizzBuzzerSpecK : SpecK
{
  FizzBuzzerSpecK() { /***/ }
}
```

For a test suite that tests an instance class, we add a generic parameter:

```csharp
[Subject (typeof (BankAccount), "Deposit")]
public class BankAccountSpecK : SpecK<BankAccount>
{
  public override BankAccount CreateSubject() { /***/ }

  BankAccountSpecK() { /***/ }
}
```

As you'll see later, you don't necessarily have to implement the `CreateSubject` method by yourself.

### About Context

For every arrangement and assertion, you'll have access to the lambda parameter `x` which represents the context. There is quite a lot information contained:

- `Subject` - Subject type instance
- `Result` - Result of non-void actions
- `Exception` - Exception caught from action
- `Duration` - 

| Property    | Description                                |
|-------------|--------------------------------------------|
| `Subject`   | Subject instance if testing instance types |
| `Result`    | Result of non-void actions                 |
| `Exception` | Exception thrown by the action             |
| `Duration`  | Duration of executing the action           |
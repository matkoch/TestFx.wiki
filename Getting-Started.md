This article describes how you get started with TestFx.SpecK.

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

## Break the Rules

In SpecK the test would look like this:

```csharp
int Number;

FizzBuzzerSpec() // ctor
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

FizzBuzzerSpec () // ctor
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

Given the complete test suites for [NUnit](https://gist.github.com/matkoch/4bc3634a4be47d309038) and [MSpec](https://gist.github.com/matkoch/91993304a903551de1aa), SpecK produces a total LOC of only 33% compared to its rivals (50% when removing readability blank lines). Thanks to the fluent syntax, we are able to state the action only once and add multiple test cases to it; each consisting of a declarative name and a set of arrangements and assertions.

### Declaring Class

So far, we only talked about what to write into the constructor of the test suite. Of course there must be a special class declaration that provides access to the `Specify` method:

```csharp
[Subject (typeof (FizzBuzzer), "Calculate")]
public class FizzBuzzerSpec : Spec
{
  FizzBuzzerSpec() { /* test cases */ }
}
```

For a test suite that tests an instance class, we add a generic parameter:

```csharp
[Subject (typeof (BankAccount), "Deposit")]
public class BankAccountSpec : Spec<BankAccount>
{
  public override BankAccount CreateSubject() { return new BankAccount(initialBalance: 10m); }

  decimal Amount;

  BankAccountSpec()
  {
    Specify(x => x.Deposit(Amount))
      // ...
  }
}
```

Access to the subject in the `Specify` call is provided through the lambda parameter. You don't necessarily have to implement the `CreateSubject` method by yourself. SpecK is smart enough to create the subject instance on its own if there is enough information:

```csharp
[Subject (typeof (BankAccount), "Deposit")]
public class BankAccountSpec : Spec<BankAccount>
{
  [Injected] static decimal InitialBalance = 10m;

  BankAccountSpec() { /* test cases */ }
}
```

SpecK will match fields marked with the `Injected` attribute to the necessary constructor arguments by name (case-insensitive), which eliminates setup code. This functionality can interleave with other extensions that generate fakes or random data.

### About Context

When testing an action with a `Specify` call, all `Given` and `It` calls will automatically have access to various data related to the execution of the action:

| Property    | Description                                |
|-------------|--------------------------------------------|
| `Subject`   | Subject instance if testing instance types |
| `Result`    | Result of non-void actions                 |
| `Exception` | Exception thrown by the action             |
| `Duration`  | Duration of executing the action           |

Note that no additional assignment or catching is required to access `Result` and `Exception`.
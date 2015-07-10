This article describes how to start with TestFx.Specifications and how it [improves readability compared to other frameworks](https://github.com/matkoch/TestFx/wiki/Motivation#readability).

### Subject Type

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

### Traditional AAA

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

### Breaking traditions

In TestFx.Specifications the test would look like this:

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


| Line | Description | In NUnit               | In MSpec         |
|:----:|-------------|------------------------|------------------|
| #1   | Action      | Second third of method | Because field    |
| #2   | TestCase    | Test method name       | Test class name  |
| #3   | Arrangement | First third of method  | Establish field  |
| #4   | Assertion   | Last third of method   | It fields        |

At first glance, there is no really benefit; we have all the same constructs, but in a different order, which might cause additional cognitive effort. But how does it look like if we complete the test suite with all outstanding test cases?

```csharp
int Number;

FizzBuzzerSpecK ()
{
  Specify (x => FizzBuzzer.Calculate (Number))
      .DefaultCase (_ => _
          .Given ("Number is 3", x => Number = 3)
          .It ("returns Fizz", x => x.Result.Should().Be("Fizz")))
      .Case ("Dividable by 3", _ => _
          .Given ("Number is 3", x => Number = 3)
          .It ("returns Fizz", x => x.Result.Should().Be("Fizz"))
      .Case ("Dividable by 5", _ => _
          .Given ("Number is 3", x => Number = 3)
          .It ("returns Fizz", x => x.Result.Should().Be("Fizz"))
      .Case ("Dividable by 3 and 5", _ => _
          .Given ("Number is 3", x => Number = 3)
          .It ("returns Fizz", x => x.Result.Should().Be("Fizz"));
}
```


| Line | Description | In TestFx.Specifications | In NUnit               | In MSpec         |
|:----:|-------------|--------------------------|------------------------|------------------|
| #1   | Action      | Specify call             | Second third of method | Because field    |
| #2   | TestCase    | Case call                | Test method name       | Test class name  |
| #3   | Arrangement | Given call               | First third of method  | Establish field  |
| #4   | Assertion   | It call                  | Last third of method   | It fields        |
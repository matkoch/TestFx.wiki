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

Whether you use [NUnit](https://github.com/nunit), [XUnit](https://github.com/xunit/xunit), [MSpec](https://github.com/machine/machine.specifications) or any other TDD/BDD framework, you will end up following the [AAA pattern](http://c2.com/cgi/wiki?ArrangeActAssert). As an example, the test case _Dividable by 3 -> return Fizz_ could look like this:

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

(For completeness, here are the full test suites for [NUnit](https://gist.github.com/matkoch/4bc3634a4be47d309038) and [MSpec](https://gist.github.com/matkoch/91993304a903551de1aa).)

### Breaking traditions

| Line | Description | In NUnit                    | In MSpec         |
|:----:|-------------|-----------------------------|------------------|
|  1   | Action      | Second third of test method | Because field    |
|  2   | TestCase    | Test method name            | Test class name  |
|  3   | Arrangement | First third of test method  | Establish field  |
|  4   | Assertion   | Last third of test method   | It fields        |
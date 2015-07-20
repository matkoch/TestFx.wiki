## Declaring Class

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
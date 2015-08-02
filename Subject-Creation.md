In order to enable subject creation features, test classes must inherit from `Spec<T>` specifying `T` as the subject types. Only then, subject instances can be created using:

- [Reflection](#reflection-based-subject-creation)
- [Overload](#overload-based-subject-creation)
- [Enqueuing](#enqueued-subject-creation)

No matter which feature is used, subject creation will be listed as `<Create_Subject>` in the test overview.

For all further explanations we will use the `BankAccount` class as reference:

```csharp
public class BankAccount
{
  public BankAccount (decimal initialBalance) { /* initialization */ }

  public void Deposit (decimal amount) { }
}
```

## Reflection-based Subject Creation

Given the fact that the subject type declares a single public constructor, SpecK will use all fields marked with `Injected` to fulfill the argument list, and create the instance as first arrangement for each test:

```csharp
public class BankAccountSpec : Spec<BankAccount>
{
  [Injected] static decimal InitialBalance = 10m;

  BankAccountSpec ()
  {
    Specify (x => x.Deposit(Amount))
        // ...
  }
}
```

Arguments must match by type and name (case-insensitive). Note that fields must be either static (see [ResetInstanceFields extension]()) or initialized using another extension (e.g., [FakeItEasy]() or [Farada]() extension).

This creation supports using the subject instance in [global case setups](setups-&-cleanups#global-case-setup)

## Overload-based Subject Creation

If the reflection-based creation does not fit, it's probably the best way to override the `CreateSubject` method:

```csharp
public class BankAccountSpec : Spec<BankAccount>
{
  public override BankAccount CreateSubject()
  { 
    return new BankAccount(initialBalance: 10m);
  }

  BankAccountSpec ()
  {
    Specify (x => x.Deposit(Amount))
        // ...
  }
}
```

This creation supports using the subject instance in [global case setups](setups-&-cleanups#global-case-setup)

## Enqueued Subject Creation

For special purposes when the subject must be created individually for a test case, the `GivenSubject` method can be used:

```csharp
public class BankAccountSpec : Spec<BankAccount>
{
  BankAccountSpec()
  {
    Specify (x => x.Deposit(Amount))
        .DefaultCase (_ => _
             .Given ("first arrangement", x => { })
             .GivenSubject ("with special balance", x => new BankAccount (1337m))
             .Given ("third arrangement", x => { })
             // ...
  }
}
```

Note that the subject creation will be enqueued between the other arrangements. The execution in the example would be `first arrangement, subject creation, third arrangement`.
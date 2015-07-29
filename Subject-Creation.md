In order to enable subject creation features, test classes must inherit from `Spec<T>` specifying `T` as the subject type.

Only then SpecK offers various options to create the subject instance for a test:

- [Reflection](#reflection)
- [Overload](#overload)
- Enqueued

For all further explanations we will use the `BankAccount` class as reference:

```csharp
public class BankAccount
{
  public BankAccount (decimal initialBalance) { /* initialization */ }
}
```

## Reflection

Given the fact that the subject type declares a single public constructor, SpecK will use all fields marked with `Injected` to fulfill the argument list, and create the instance as first arrangement for each test:

```csharp
public class BankAccountSpec : Spec<BankAccount>
{
  [Injected] static decimal InitialBalance = 10m;

  BankAccountSpec() { /* test cases */ }
}
```

Arguments must match case-insensitive by name and have the appropriate type. Note that fields must be either static (see [ResetInstanceFields extension]()) or initialized using another extension (e.g., [FakeItEasy]() or [Farada]() extension).

This option supports using the subject instance in [global case setups](setups-&-cleanups#global-case-setup)

## Overload

If the reflection-based creation does not fit, it's probably the best way to override the `CreateSubject` method:

```csharp
public class BankAccountSpec : Spec<BankAccount>
{
  public override BankAccount CreateSubject() { return new BankAccount(initialBalance: 10m); }

  BankAccountSpec() { /* test cases */ }
}
```
This option supports using the subject instance in [global case setups](setups-&-cleanups#global-case-setup)


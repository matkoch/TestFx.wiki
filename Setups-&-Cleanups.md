SpecK offers various options to specify setup and cleanup code:

- [Assembly Setup](#assembly-setup)
- [Suite Setup](#suite-setup)
- [Global Case Setup](#global-case-setup)
- [Local Case Setup](#local-case-setup)

## Assembly Setup

By inheriting from `IAssemblySetup` you can create setup/cleanup logic that is executed *once* for all test suites in an assembly (similar to NUnits setup fixture):

```csharp
public class DatabaseAssemblySetup : IAssemblySetup
{
  DbContext Context;

  public void Setup () { /* create connection */ }
  public void Cleanup () { /* close connection */ }
}
```

Because the outcome of assembly setups is crucial, SpecK injects them into test suites:

```csharp
public class MySpec : Spec
{
  [AssemblySetup] DatabaseAssemblySetup DatabaseAssemblySetup;
}
```

Note that assembly setups are *only* executed if they are imported by at least one test suite. It is likely to create a base class, if many test suites depend on the same assembly setup.

## Suite Setup

On suite-level you can use `SetupOnce` to execute the code only *once* for all test cases:

```csharp
public class MySpec : Spec
{
  MySpec()
  {
    SetupOnce (setup: CreateDatabase, cleanup: DropDatabase);
    SetupOnce (setup: CreateTables, cleanup: DropTables);
  }
}
```

Setup and cleanup delegates are always specified as a tuple and are executed in nested fashion, e.g., the order of the example would be `CreateDatabase, CreateTables, <Test1>, ..., <TestN>, DropTables, DropDatabase`. Note that the execution engine will only execute the cleanups, if their related setup was executed successfully. For example, if `CreateTable` fails, the execution will be `CreateDatabase, CreateTable, DropDatabase`.

## Global Case Setup

With `Setup` you can declare setup and cleanup code that is execute for *each* case:

```csharp
public class MySpec : Spec<DomainType>
{
  MySpec()
  {
    Setup (SetupSubjectInstance, CleanupSubjectInstance);
  }

  void SetupSubject(ITestContext<DomainType> context) { }
  void CleanupSubject(ITestContext<DomainType> context) { }
}
```

In this case, the execution will be `SetupSubject, <Test1>, CleanupSubject`, then `SetupSubject, <Test2>, CleanupSubject` and so on.

Note that if you use the [automated subject creation](subject-creation) facilities, you will be able to access the subject instance from within the setup and cleanup methods.

## Local Case Setup

For individual setups and cleanups, you can use the various `GivenUsing` overloads:

```csharp
public class MySpec : Spec
{
  MySpec()
  {
    Specify (x => Foo.Bar())
        .DefaultCase (_ => _
             .GivenUsing (new CultureContext ("en-US"))
             .Given ("custom arrangement", x => { })
             .GivenUsing (setup: SetupStuff, cleanup: CleanupStuff))
             .It ("assertion", x => { }));
  }

  public class CultureContext : IDisposable
  {
    public CultureContext (string culture) { /* save old and set new culture */ }
    public void Dispose() { /* restore old culture */ }
  }
}
```

As mentioned before, the execution engine will skip cleanups if their related setups were not successful. Usage can also be extended into much cleaner calls like `GivenUsingCulture ("en-US")`.
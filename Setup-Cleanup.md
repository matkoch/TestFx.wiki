Like other frameworks, SpecK allows to specify setup and cleanup code on various levels:

- [Per Assembly](#assembly-level)
- [Per Suite](#suite-level)
- Per Case

## Assembly-Level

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
  [AssemblySetup] DatabaseAssemblySetup;
}
```

Note that assembly setups are *not* executed if they are not imported by any test suite. It is likely to create a base class, if many test suites depend on an assembly setup.

## Suite-Level

On suite-level you can use `SetupOnce` to execute the code only *once* for all test cases:

```csharp
public class MySpec : Spec
{
  MySpec()
  {
    Setup (setup: CreateDatabase, cleanup: DropDatabase);
    Setup (setup: CreateTables, cleanup: DropTables);
  }
}
```

Setup and cleanup delegates are always specified as a tuple and are executed in nested fashion, e.g., the order of the example would be `CreateDatabase, CreateTables, <Test>, DropTables, DropDatabase`. Note that the execution engine will only execute the cleanups, if their related setup was executed successfully. For example, if `CreateTable` fails, the execution will be `CreateDatabase, CreateTable, DropDatabase`.
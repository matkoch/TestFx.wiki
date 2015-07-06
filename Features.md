### Implemented

Targeting **boiler-plate code**, automatically ...

- Create subject type if all constructor arguments are marked with `InjectedAttribute`.
- Catch exceptions for actions.
- Create fakes if marked with `FakedAttribute` or `DummyAttribute`.
- Create test data if marked with `AutoAttribute`.

Targeting **extensibility** and **flexibility**, allow to ...

- Design domain-specific languages for testing specific subject/result types.
- Define contexts as arrangements. Their disposal is executed with regard of their position in the arrangements.
- Custom create the subject type per test class.
- Ad-hoc create the subject type per test case.

Targeting **tooling**:

- Add reference to tested subject type and method name.
- Run and debug tests with ReSharper.
- Run tests with console runner.
- Run tests with TeamCity and result reporting.

Targeting **project itself**:

- CodeBetter TeamCity continuous integration build 
- One-click NuGet package push
- One-click ReSharper Gallery push

### Roadmap

**In progress** ...

- Allow to switch between subject type and test by shortcut, which is done through caching `SubjectAttribute` usages. A proof of concept was realized; safe-implementation and performance testing is needs to be done.
- In ReSharper, allow to run tests from subject context, meaning that you can execute all tests applying to a subject type by hitting a shortcut in the subject type itself.
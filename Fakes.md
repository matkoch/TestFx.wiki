When testing components or units in isolation, it is a common prerequisite to create and setup fakes. After [enabling](Test-Extensions#Enabling) the `FakeItEasyTestExtension` (available in [TestFx.FakeItEasy](https://www.nuget.org/packages/TestFx.FakeItEasy/)) you can declaratively dispatch this task to SpecK:

```csharpx
[Faked] IServiceProvider ServiceProvider;
[Faked] [ReturnedFrom ("ServiceProvider")] object Service;
```

When using the `Faked` attribute, fields will be initialized with `A.Fake<T>()`, which is shown in the overview as `<Create_Fakes>`. By adding the `ReturnedFrom` attribute the `ServiceProvider` will be setup with `A.CallTo(ServiceProvider).WithReturnType<object>().Returns(Service)`, which is shown as `<Setup_Fakes>`.

Both features play nicely with the [subject creation feature](subject-creation), so that you can mark all interface dependencies as `[Injected] [Faked]`.
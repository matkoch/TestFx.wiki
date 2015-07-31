When testing components or units in isolation, it is a common prerequisite to create and setup fakes. When using the `FakeItEasyTestExtension` you can declarative dispatch this task to SpecK:

```csharpx
[Faked] IServiceProvider ServiceProvider;
[Faked, ReturnedFrom ("ServiceProvider")] object Service;
```

The `Faked` attribute initializes the fields with `A.Fake<T>()`. By adding the `ReturnedFrom` attribute, the extension will setup the `ServiceProvider` with `A.CallTo(ServiceProvider).WithReturnType<T>().Returns(Service)`.
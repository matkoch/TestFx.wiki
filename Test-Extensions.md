## Enabling

Test extensions are enabled by referencing them using the `UseTestExtension` attribute:

```csharp
[assembly: UseTestExtension(typeof(ResetInstanceFieldsTestExtensions))]
```

Extensions are mostly automatically enabled for your project when adding the related NuGet package (i.e., there is a file added to `_TestExtensions` by NuGet).
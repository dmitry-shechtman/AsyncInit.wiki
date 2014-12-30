Since Silverlight doesn't allow anyone other than the declaring type access to private members, you must declare an internal (rather than private) constructor and expose it to `Ditto.AsyncInit` by adding the following to `Properties\AssemblyInfo.cs`:

```csharp
[assembly: InternalsVisibleTo("Ditto.AsyncInit")]
```

Since all asynchronously initialized types must declare internal constructors (on Silverlight), it is advisable to keep them in an assembly of their own, in order to prevent others from inadvertently accessing uninitialized instances thereof.
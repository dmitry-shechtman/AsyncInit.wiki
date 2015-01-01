0. Install `Ditto.AsyncInit`:

    ```powershell
    Install-Package Ditto.AsyncInit
```

1. Determine the types of the initialization arguments (if any), e.g. `IProgress<long>`.

2. Derive from the corresponding `AsyncInitBase` or `CancelableAsyncInitBase` _(recommended)_, specifying your class as the first generic type argument:

    ```csharp
    using Ditto.AsyncInit;

    class UniversalAnswerService : CancelableAsyncInitBase<UniversalAnswerService, IProgress<long>>
    {
        public int Answer { get; private set; }
    }
```

3. Implement a private (or [internal](Silverlight)) parameterless constructor, passing `null` as parameter to `base`:

    ```csharp
        private UniversalAnswerService()
            : base(null)
        {
        }
```

4. Override `InitAsync()`:

    ```csharp
        protected override async Task InitAsync(IProgress<long> progress, CancellationToken cancellationToken)
        {
            await Task.Delay(TimeSpan.FromDays(7500000 * 365.25), cancellationToken);
            Answer = 42;
        }
```

**Done!** Your class may now be consumed asynchronously:

```csharp
var service = await UniversalAnswerService.Create(progress, cancellationToken);
var answer = service.Answer;
```

0. Install [`Ditto.AsyncInit.Unity`](https://www.nuget.org/packages/Ditto.AsyncInit.Unity).

1. Define the interface:

    ```csharp
    interface IUniversalAnswerService
    {
        int Answer { get; }
    }
```

2. Implement it, deriving from an appopriate `AsyncInitBase` or `CancelableAsyncInitBase` _(recommended)_:

    ```csharp
    using Ditto.AsyncInit;

    class UniversalAnswerService : CancelableAsyncInitBase<UniversalAnswerService>, IUniversalAnswerService
    {
        private UniversalAnswerService()
            : base(null)
        {
        }

        protected override async Task InitAsync(CancellationToken cancellationToken)
        {
            await Task.Delay(TimeSpan.FromDays(7500000 * 365.25), cancellationToken);
            Answer = 42;
        }

        public int Answer { get; private set; }
    }
```

2. Register the mapping with the container:

    ```csharp
    using Ditto.AsyncInit.Unity;

    container.RegisterAsyncType<IUniversalAnswerService, UniversalAnswerService>(new ContainerControlledLifetimeManager());
```

3. Resolve the interface:

    ```csharp
    using Ditto.AsyncInit.Unity;

    var service = await container.ResolveAsync<IUniversalAnswerService>(cancellationToken);
    var answer = service.Answer;
```

**Note:** When targeting Windows Phone 8.1 (WinRT) use the following command for installing:
```powershell
Install-Package Ditto.AsyncInit.Unity -Pre
```
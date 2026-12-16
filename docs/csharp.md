## 11. C# / .NET

- Use `using` for every `IDisposable`
- Install a custom `SynchronizationContext` in `Program.cs` when `await` continuations must return to a UI thread
- Parallel loops pass `MaxDegreeOfParallelism` and observe cancellation through `ParallelOptions` and `state.Stop()`
- Tests disable parallelization when shared static state exists, reset singletons in constructor and dispose, and create isolated temp dirs with `Path.GetTempPath()` plus a GUID cleaned up in `Dispose()`
- File writes are atomic via a `.tmp` file followed by `File.Move(tmp, final, overwrite: true)`
- Use `Path.Combine` and `Environment.GetFolderPath`; validate file extensions before parsing; never leak streams or readers

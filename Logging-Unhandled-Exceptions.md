# Logging Unhandled Exceptions

.NET MAUI does not provide a single cross-platform event that covers all unhandled exception paths. The underlying .NET and native platforms have their own exception handling mechanisms.

For managed exceptions, the general .NET mechanism is `AppDomain.CurrentDomain.UnhandledException`:
```csharp
AppDomain.CurrentDomain.UnhandledException += (sender, args) =>
{
    // Log args.ExceptionObject
};
```

However, platform-specific exception handling can require additional hooks.

## Android

On Android, unhandled managed exceptions that are translated into Android `throwables` can be observed through `Android.Runtime.AndroidEnvironment.UnhandledExceptionRaiser`:
```csharp
Android.Runtime.AndroidEnvironment.UnhandledExceptionRaiser += (sender, args) =>
{
    // Log args.Exception
};
```
## iOS

.NET for iOS has exception marshaling between managed and Objective-C code. The runtime exposes `Runtime.MarshalManagedException` and `Runtime.MarshalObjectiveCException` for observing exceptions crossing the managed/native boundary.

The exception marshaling behavior depends on the runtime and configuration. In particular, `UnwindNativeCode` is not universally applicable and isn't available when using CoreCLR.

See [Exception marshaling](https://learn.microsoft.com/en-us/dotnet/ios/advanced-concepts/exception-marshaling) for details.

## NLog.Targets.MauiLog

**NLog.Targets.MauiLog** provides a unified setup method for registering platform-specific unhandled-exception handlers:
```csharp
NLog.LogManager.Setup().RegisterMauiLog((sender, ex) =>
{
    NLog.LogManager.GetLogger("Application")
        .Fatal(ex, "Unhandled Exception");
});
```

This sets up the platform-specific handlers supported by MauiLog and forwards the exceptions to the supplied callback.

## Unobserved task exceptions

Applications can also monitor unobserved task exceptions:
```csharp
TaskScheduler.UnobservedTaskException += (sender, args) =>
{
    NLog.LogManager.GetLogger("Application")
        .Error(args.Exception, "Unobserved Task Exception");
};
```

`TaskScheduler.UnobservedTaskException` is separate from unhandled-exception handling and should be treated as an additional diagnostic hook rather than a replacement for it.
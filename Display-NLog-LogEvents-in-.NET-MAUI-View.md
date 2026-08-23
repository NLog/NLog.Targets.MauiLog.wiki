This guide shows a simple way to display NLog log events directly inside a .NET MAUI application.

The approach consists of three steps:
- Define a `LogRecord`
- Forward NLog events to an `ObservableCollection<LogRecord>`
- Display the collection using a MAUI `CollectionView`

The result is a simple in-app log viewer without introducing a dedicated logging UI component.

## 1. Define LogRecord
First, define the information you want to display.
```csharp
public sealed record LogRecord(
    DateTime Timestamp,
    LogLevel Level,
    string Logger,
    string Message,
    Exception? Exception);
```

## 2. Forward NLog events to the collection
Use an NLog `MethodCallTarget` for converting `LogEventInfo` and adding to the `LogRecords`-collection.

The method can look like this:
```csharp
public static class MauiProgram
{
    public static ObservableCollection<LogRecord> LogRecords { get; } = new();

    public static MauiApp CreateMauiApp()
    {
        var builder = MauiApp.CreateBuilder();

        builder.Logging.ClearProviders();

        var logViewerTarget = new MethodCallTarget("MauiLogViewer", (logEvent, args) => AddLogEvent(logEvent));

        NLog.LogManager.Setup()
            .RegisterMauiLog()
            .LoadConfiguration(cfg => cfg
                .ForLogger()
                .FilterMinLevel(NLog.LogLevel.Info)
                .WriteToMauiLog()
                .WriteTo(logViewerTarget));

        builder.Logging.AddNLog();

        builder.UseMauiApp<App>();

        return builder.Build();
    }

    private static void AddLogEvent(LogEventInfo logEvent)
    {
        var record = new LogRecord(
            logEvent.TimeStamp,
            logEvent.Level,
            logEvent.LoggerName,
            logEvent.FormattedMessage,
            logEvent.Exception);

        // MainThread ensure log events coming from background threads are added using the UI-thread.
        MainThread.BeginInvokeOnMainThread(() =>
        {
            LogRecords.Add(record);

            const int maxRecords = 500;

            // Avoid growing the collection indefinitely.
            while (LogRecords.Count > maxRecords)
                LogRecords.RemoveAt(0);
        });
    }
}
```

The important point is that you don't need to replace your existing logging configuration. The target is simply another destination for the same NLog events.

The maximum number of records is also controlled by the target. The `ObservableCollection` itself remains a normal MAUI/.NET collection.

## 3. Display the records
MAUI's `CollectionView` can display the `ObservableCollection` directly.

For example:
```xml
<CollectionView ItemsSource="{x:Static local:MauiProgram.LogRecords}">
    <CollectionView.ItemTemplate>
        <DataTemplate>
            <Grid
                Padding="8,4"
                ColumnDefinitions="Auto,Auto,Auto,*"
                ColumnSpacing="12">

                <Label Grid.Column="0"
                    Text="{Binding Timestamp, StringFormat='{0:HH:mm:ss.fff}'}" />

                <Label Grid.Column="1"
                    Text="{Binding Level}" />

                <Label Grid.Column="2"
                    Text="{Binding Logger}" />

                <Label Grid.Column="3"
                    Text="{Binding Message}" />
            </Grid>
        </DataTemplate>
    </CollectionView.ItemTemplate>
</CollectionView>
```

You now have a simple log view showing:

| Timestamp | Level | Logger | Message |
| --- | --- | --- | --- |
| 12:31:02.123 | Info | MyApp.Api | Request started |
| 12:31:03.002 | Warn | MyApp.Database | Query took 842 ms |
| 12:31:03.114 | Error | MyApp.Api | Request failed |

The basic `LogRecord` can be extended to also include structured information like `IReadOnlyDictionary<string, object?> Properties` if needed.

You can also add filtering, searching, level-specific colors, a clear button, or automatic scrolling without changing the basic NLog integration.

## Summary
The complete setup is intentionally simple:
```
LogEventInfo
    ↓
MethodCallTarget
    ↓
LogRecord
    ↓
ObservableCollection<LogRecord>
    ↓
CollectionView
```
This gives you a lightweight in-app NLog viewer while keeping the existing NLog configuration and logging calls unchanged.
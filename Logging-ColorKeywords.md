# Color Keywords & Keyword Detection

## Auto-Detection of Keywords

The logging system automatically detects keywords in log messages and routes them to appropriate listeners. Keywords are matched case-insensitively and can trigger special handling for alerts, visualizations, or issue tracking.

## Keyword Detection Code

The core keyword detection is performed by analyzing log message content:

```csharp
using System.Text.RegularExpressions;
using System.Collections.Generic;

namespace RevitDevTool.Logging;

public static class KeywordDetector
{
    private static readonly Dictionary<string, LogLevel> CriticalKeywords = new()
    {
        ["CRITICAL"] = LogLevel.Critical,
        ["FATAL"] = LogLevel.Critical,
        ["PANIC"] = LogLevel.Critical,
        ["SECURITY BREACH"] = LogLevel.Critical,
        ["UNAUTHORIZED"] = LogLevel.Critical,
        ["PERMISSION DENIED"] = LogLevel.Critical
    };

    private static readonly Dictionary<string, LogLevel> ErrorKeywords = new()
    {
        ["ERROR"] = LogLevel.Error,
        ["FAILED"] = LogLevel.Error,
        ["EXCEPTION"] = LogLevel.Error,
        ["TIMEOUT"] = LogLevel.Error,
        ["INVALID"] = LogLevel.Error,
        ["NOT FOUND"] = LogLevel.Error,
        ["NULL REFERENCE"] = LogLevel.Error,
        ["ACCESS VIOLATION"] = LogLevel.Error
    };

    private static readonly Dictionary<string, LogLevel> WarningKeywords = new()
    {
        ["WARNING"] = LogLevel.Warning,
        ["DEPRECATED"] = LogLevel.Warning,
        ["OBSOLETE"] = LogLevel.Warning,
        ["PERFORMANCE"] = LogLevel.Warning,
        ["MEMORY"] = LogLevel.Warning,
        ["LEAK"] = LogLevel.Warning,
        ["RETRY"] = LogLevel.Warning
    };

    public static LogLevel DetectKeywordLevel(string message)
    {
        if (string.IsNullOrEmpty(message))
            return LogLevel.Information;

        var upperMessage = message.ToUpperInvariant();

        // Check critical first, then error, then warning
        foreach (var keyword in CriticalKeywords.Keys)
            if (upperMessage.Contains(keyword))
                return LogLevel.Critical;

        foreach (var keyword in ErrorKeywords.Keys)
            if (upperMessage.Contains(keyword))
                return LogLevel.Error;

        foreach (var keyword in WarningKeywords.Keys)
            if (upperMessage.Contains(keyword))
                return LogLevel.Warning;

        return LogLevel.Information;
    }

    public static IEnumerable<string> ExtractKeywords(string message)
    {
        if (string.IsNullOrEmpty(message))
            yield break;

        var upperMessage = message.ToUpperInvariant();

        foreach (var keyword in CriticalKeywords.Keys.Concat(ErrorKeywords.Keys).Concat(WarningKeywords.Keys))
        {
            if (upperMessage.Contains(keyword))
                yield return keyword;
        }
    }
}
```

---

## Production Custom Listeners

### 1. AlertingListener - Critical Alert Routing

Route critical messages to alert dialogs and send notifications to administrators:

```csharp
using System.Diagnostics;
using System.Collections.Concurrent;
using Microsoft.Extensions.Logging;

namespace RevitDevTool.Logging.Listeners;

/// <summary>
/// TraceListener that monitors for critical keywords and raises alerts.
/// Sends admin notifications and triggers visual warnings in the UI.
/// </summary>
public sealed class AlertingListener : TraceListener
{
    private readonly INotificationService _notificationService;
    private readonly ConcurrentQueue<AlertEvent> _alertQueue;
    private readonly Timer _processTimer;
    private readonly HashSet<string> _criticalKeywords;

    public class AlertEvent
    {
        public string Message { get; set; } = string.Empty;
        public LogLevel Severity { get; set; }
        public DateTime Timestamp { get; set; }
        public string? Source { get; set; }
        public Exception? Exception { get; set; }
    }

    public AlertingListener(INotificationService notificationService)
    {
        _notificationService = notificationService;
        _alertQueue = new ConcurrentQueue<AlertEvent>();
        _criticalKeywords = new HashSet<string>(StringComparer.OrdinalIgnoreCase)
        {
            "CRITICAL", "FATAL", "PANIC", "SECURITY", "UNAUTHORIZED",
            "NULL REFERENCE", "ACCESS VIOLATION", "UNKNOWN ERROR"
        };

        // Process alerts asynchronously every 100ms
        _processTimer = new Timer(
            _ => ProcessAlerts(),
            null,
            TimeSpan.FromMilliseconds(100),
            TimeSpan.FromMilliseconds(100));
    }

    public override bool IsThreadSafe => true;

    public override void TraceEvent(
        TraceEventCache? eventCache,
        string source,
        TraceEventType eventType,
        int id,
        string? message)
    {
        if (ContainsCriticalKeyword(message))
        {
            _alertQueue.Enqueue(new AlertEvent
            {
                Message = message ?? string.Empty,
                Severity = ToLogLevel(eventType),
                Timestamp = DateTime.UtcNow,
                Source = source
            });
        }
    }

    public override void TraceEvent(
        TraceEventCache? eventCache,
        string source,
        TraceEventType eventType,
        int id,
        string? format,
        params object?[]? args)
    {
        var message = args != null && args.Length > 0
            ? string.Format(format ?? "", args)
            : format;

        TraceEvent(eventCache, source, eventType, id, message);
    }

    public override void Write(string? message)
    {
        if (ContainsCriticalKeyword(message))
        {
            _alertQueue.Enqueue(new AlertEvent
            {
                Message = message ?? string.Empty,
                Severity = LogLevel.Error,
                Timestamp = DateTime.UtcNow
            });
        }
    }

    public override void WriteLine(string? message)
    {
        Write(message);
    }

    private bool ContainsCriticalKeyword(string? message)
    {
        if (string.IsNullOrEmpty(message))
            return false;

        var upperMessage = message.ToUpperInvariant();
        return _criticalKeywords.Any(keyword => upperMessage.Contains(keyword));
    }

    private void ProcessAlerts()
    {
        var alertsToProcess = new List<AlertEvent>();

        while (_alertQueue.TryDequeue(out var alert))
        {
            alertsToProcess.Add(alert);
        }

        foreach (var alert in alertsToProcess)
        {
            try
            {
                // Show visual alert in UI
                var severity = alert.Severity switch
                {
                    LogLevel.Critical => "🔴 CRITICAL",
                    LogLevel.Error => "🟠 ERROR",
                    LogLevel.Warning => "🟡 WARNING",
                    _ => "ℹ️ INFO"
                };

                // Send notification
                _notificationService.Alert(
                    title: $"{severity}: {alert.Source}",
                    message: alert.Message,
                    isUrgent: alert.Severity == LogLevel.Critical);

                // Send admin email for critical issues
                if (alert.Severity == LogLevel.Critical)
                {
                    SendAdminNotification(alert);
                }
            }
            catch (Exception ex)
            {
                System.Diagnostics.Debug.WriteLine($"AlertingListener error: {ex.Message}");
            }
        }
    }

    private void SendAdminNotification(AlertEvent alert)
    {
        try
        {
            var subject = $"RevitDevTool CRITICAL ALERT: {alert.Source}";
            var body = $@"
Critical Alert Detected
========================
Level: {alert.Severity}
Source: {alert.Source}
Time: {alert.Timestamp:yyyy-MM-dd HH:mm:ss}
Message: {alert.Message}
";

            _notificationService.SendEmail(
                recipients: new[] { "devops-team@example.com" },
                subject: subject,
                body: body,
                isUrgent: true);
        }
        catch (Exception ex)
        {
            System.Diagnostics.Debug.WriteLine($"Failed to send admin notification: {ex.Message}");
        }
    }

    private LogLevel ToLogLevel(TraceEventType eventType) => eventType switch
    {
        TraceEventType.Critical => LogLevel.Critical,
        TraceEventType.Error => LogLevel.Error,
        TraceEventType.Warning => LogLevel.Warning,
        _ => LogLevel.Information
    };

    public override void Dispose()
    {
        ProcessAlerts();
        _processTimer?.Dispose();
        base.Dispose();
    }
}
```

### 2. ColorizedFileWriter - Colored Output by Keyword

Write logs to file with ANSI color codes based on keywords and severity:

```csharp
using System.Diagnostics;
using System.Text;
using System.IO;

namespace RevitDevTool.Logging.Listeners;

/// <summary>
/// TraceListener that writes logs to file with color prefixes based on severity.
/// Uses ANSI escape codes for compatibility with modern terminals and log viewers.
/// </summary>
public sealed class ColorizedFileWriter : TraceListener
{
    private readonly string _logFilePath;
    private readonly object _syncLock = new();

    // ANSI color codes
    private const string ResetColor = "\u001b[0m";
    private const string RedColor = "\u001b[31m";
    private const string YellowColor = "\u001b[33m";
    private const string GreenColor = "\u001b[32m";
    private const string BlueColor = "\u001b[34m";
    private const string MagentaColor = "\u001b[35m";

    private readonly Dictionary<TraceEventType, string> _colorMap = new()
    {
        [TraceEventType.Critical] = RedColor + "❌",
        [TraceEventType.Error] = RedColor + "❌",
        [TraceEventType.Warning] = YellowColor + "⚠️",
        [TraceEventType.Information] = GreenColor + "ℹ️",
        [TraceEventType.Verbose] = BlueColor + "📝",
        [TraceEventType.Start] = MagentaColor + "▶️",
        [TraceEventType.Stop] = MagentaColor + "⏹️",
        [TraceEventType.Transfer] = MagentaColor + "↪️"
    };

    public ColorizedFileWriter(string logFilePath = "./colored.log")
    {
        _logFilePath = logFilePath;
        Directory.CreateDirectory(Path.GetDirectoryName(_logFilePath) ?? ".");
    }

    public override bool IsThreadSafe => true;

    public override void TraceEvent(
        TraceEventCache? eventCache,
        string source,
        TraceEventType eventType,
        int id,
        string? message)
    {
        lock (_syncLock)
        {
            try
            {
                var colorPrefix = _colorMap.TryGetValue(eventType, out var color)
                    ? color
                    : BlueColor + "• ";

                var timestamp = DateTime.Now.ToString("HH:mm:ss.fff");
                var level = eventType.ToString().PadRight(11);

                var colorizedLine = $"{colorPrefix} [{timestamp}] {level} | {source} | {message}{ResetColor}";

                File.AppendAllText(_logFilePath, colorizedLine + Environment.NewLine, Encoding.UTF8);
            }
            catch (Exception ex)
            {
                System.Diagnostics.Debug.WriteLine($"ColorizedFileWriter error: {ex.Message}");
            }
        }
    }

    public override void TraceEvent(
        TraceEventCache? eventCache,
        string source,
        TraceEventType eventType,
        int id,
        string? format,
        params object?[]? args)
    {
        var message = args != null && args.Length > 0
            ? string.Format(format ?? "", args)
            : format;

        TraceEvent(eventCache, source, eventType, id, message);
    }

    public override void TraceData(
        TraceEventCache? eventCache,
        string source,
        TraceEventType eventType,
        int id,
        object? data)
    {
        var dataStr = data?.ToString() ?? "null";
        TraceEvent(eventCache, source, eventType, id, $"Data: {dataStr}");
    }

    public override void Write(string? message)
    {
        TraceEvent(null, "Trace", TraceEventType.Information, 0, message);
    }

    public override void WriteLine(string? message)
    {
        Write(message);
    }

    public void ClearLog()
    {
        lock (_syncLock)
        {
            if (File.Exists(_logFilePath))
                File.Delete(_logFilePath);
        }
    }
}
```

### 3. IssueTrackerListener - Semantic Analysis & Issue Categorization

Route critical issues to an issue tracking system with automatic categorization:

```csharp
using System.Diagnostics;
using System.Text.RegularExpressions;

namespace RevitDevTool.Logging.Listeners;

/// <summary>
/// TraceListener that analyzes error patterns and creates issues in a tracking system.
/// Automatically categorizes issues and links related errors.
/// </summary>
public sealed class IssueTrackerListener : TraceListener
{
    private readonly IIssueTrackerService _issueTracker;
    private readonly Dictionary<string, string> _issuePatterns;
    private readonly Dictionary<string, int> _errorFrequency;
    private readonly object _syncLock = new();

    public interface IIssueTrackerService
    {
        void CreateIssue(IssueInfo issue);
        void LinkIssues(string parentId, string childId);
        void UpdateIssue(string issueId, string status);
    }

    public class IssueInfo
    {
        public string Title { get; set; } = string.Empty;
        public string Description { get; set; } = string.Empty;
        public string Category { get; set; } = string.Empty;
        public string Severity { get; set; } = "Medium";
        public Dictionary<string, string> Metadata { get; set; } = new();
    }

    public IssueTrackerListener(IIssueTrackerService issueTracker)
    {
        _issueTracker = issueTracker;
        _errorFrequency = new Dictionary<string, int>();
        _issuePatterns = new Dictionary<string, string>()
        {
            ["null reference"] = "NullReferenceException",
            ["access violation"] = "MemorySafety",
            ["out of memory"] = "OutOfMemory",
            ["permission denied"] = "Authorization",
            ["timeout"] = "Performance",
            ["deadlock"] = "Concurrency",
            ["stack overflow"] = "StackOverflow",
            ["file not found"] = "IO"
        };
    }

    public override bool IsThreadSafe => true;

    public override void TraceEvent(
        TraceEventCache? eventCache,
        string source,
        TraceEventType eventType,
        int id,
        string? message)
    {
        if (eventType != TraceEventType.Error && eventType != TraceEventType.Critical)
            return;

        lock (_syncLock)
        {
            try
            {
                var category = CategorizeIssue(message);
                TrackErrorFrequency(category, message);

                // Only create issue if frequency exceeds threshold
                if (_errorFrequency[category] >= 3)
                {
                    var issue = new IssueInfo
                    {
                        Title = ExtractTitle(message),
                        Description = message ?? string.Empty,
                        Category = category,
                        Severity = eventType == TraceEventType.Critical ? "Critical" : "High",
                        Metadata = new Dictionary<string, string>
                        {
                            ["Source"] = source,
                            ["OccurrenceCount"] = _errorFrequency[category].ToString(),
                            ["FirstOccurrence"] = DateTime.UtcNow.ToString("O"),
                            ["EventId"] = id.ToString()
                        }
                    };

                    _issueTracker.CreateIssue(issue);
                }
            }
            catch (Exception ex)
            {
                System.Diagnostics.Debug.WriteLine($"IssueTrackerListener error: {ex.Message}");
            }
        }
    }

    public override void TraceEvent(
        TraceEventCache? eventCache,
        string source,
        TraceEventType eventType,
        int id,
        string? format,
        params object?[]? args)
    {
        var message = args != null && args.Length > 0
            ? string.Format(format ?? "", args)
            : format;

        TraceEvent(eventCache, source, eventType, id, message);
    }

    public override void Write(string? message)
    {
        TraceEvent(null, "Trace", TraceEventType.Error, 0, message);
    }

    public override void WriteLine(string? message)
    {
        Write(message);
    }

    private string CategorizeIssue(string? message)
    {
        if (string.IsNullOrEmpty(message))
            return "Unknown";

        var upperMessage = message.ToUpperInvariant();

        foreach (var (pattern, category) in _issuePatterns)
        {
            if (upperMessage.Contains(pattern.ToUpperInvariant()))
                return category;
        }

        return "General";
    }

    private void TrackErrorFrequency(string category, string? message)
    {
        var key = $"{category}:{ExtractTitle(message)}";

        if (_errorFrequency.ContainsKey(key))
            _errorFrequency[key]++;
        else
            _errorFrequency[key] = 1;

        // Clean up old entries after 24 hours of tracking
        if (_errorFrequency.Count > 1000)
        {
            _errorFrequency.Clear();
        }
    }

    private string ExtractTitle(string? message)
    {
        if (string.IsNullOrEmpty(message))
            return "Unknown Error";

        var lines = message.Split(new[] { '\r', '\n' }, StringSplitOptions.RemoveEmptyEntries);
        var firstLine = lines.FirstOrDefault() ?? message;

        // Truncate to reasonable length
        return firstLine.Length > 100
            ? firstLine.Substring(0, 97) + "..."
            : firstLine;
    }
}
```

---

## Keyword Routing Patterns

### Example 1: Route Errors to Database, Warnings to File

```csharp
public class LogRoutingConfiguration
{
    public static void ConfigureRouting()
    {
        // Critical errors → Database + Alert
        Trace.Listeners.Add(new DatabaseLogSink(
            connectionString: "Server=localhost;Database=CriticalLogs;Integrated Security=true;"));
        Trace.Listeners.Add(new AlertingListener(new NotificationService()));

        // All logs → Colored File
        Trace.Listeners.Add(new ColorizedFileWriter("./logs/app.log"));

        // Issues → Issue Tracker
        Trace.Listeners.Add(new IssueTrackerListener(new JiraIntegration()));
    }
}
```

### Example 2: Keyword-Based Filtering

```csharp
public class KeywordFilteredListener : TraceListener
{
    private readonly TraceListener[] _innerListeners;
    private readonly HashSet<string> _allowedKeywords;

    public KeywordFilteredListener(
        TraceListener[] innerListeners,
        params string[] allowedKeywords)
    {
        _innerListeners = innerListeners;
        _allowedKeywords = new HashSet<string>(allowedKeywords, StringComparer.OrdinalIgnoreCase);
    }

    public override void TraceEvent(
        TraceEventCache? eventCache,
        string source,
        TraceEventType eventType,
        int id,
        string? message)
    {
        if (ContainsAllowedKeyword(message))
        {
            foreach (var listener in _innerListeners)
            {
                listener.TraceEvent(eventCache, source, eventType, id, message);
            }
        }
    }

    private bool ContainsAllowedKeyword(string? message)
    {
        if (string.IsNullOrEmpty(message))
            return false;

        var upperMessage = message.ToUpperInvariant();
        return _allowedKeywords.Any(kw => upperMessage.Contains(kw.ToUpperInvariant()));
    }

    public override void Write(string? message)
    {
        foreach (var listener in _innerListeners)
            listener.Write(message);
    }

    public override void WriteLine(string? message)
    {
        foreach (var listener in _innerListeners)
            listener.WriteLine(message);
    }
}
```

## Color & Keyword Reference

| Keyword | Level | Icon | ANSI Color |
|---------|-------|------|-----------|
| CRITICAL, FATAL, PANIC | Critical | 🔴 | Red (#31) |
| ERROR, FAILED, EXCEPTION | Error | ❌ | Red (#31) |
| WARNING, DEPRECATED, LEAK | Warning | ⚠️ | Yellow (#33) |
| INFO, SUCCESS | Information | ℹ️ | Green (#32) |
| DEBUG, VERBOSE | Debug | 📝 | Blue (#34) |

---


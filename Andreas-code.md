```csharp
public ConcurrentDictionary<DateTime, Dictionary<string, CacheData<Event>>> Events { get; }
```

```csharp
private void WeekChangedEventHandler(DateChangedEnum state)
{
    ...
}
```
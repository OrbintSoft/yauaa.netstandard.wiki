# Using the analyzer in .NET applications.
You can use this analyzer directly in your .Net based applications installing [this .nuget package](https://www.nuget.org/stats/packages/OrbintSoft.Yauaa.NetStandard).

and in your application you can use it as simple as this:

```csharp
UserAgentAnalyzer uaa = UserAgentAnalyzer
            .NewBuilder()
            .HideMatcherLoadStats()`
            .WithCache(10000)`
            .Build();

UserAgent agent = uaa.Parse("Mozilla/5.0 (Windows; U; Windows NT 5.1; en-US; rv:1.8.1.11) Gecko/20071127 Firefox/2.0.0.11");

foreach (String fieldName in agent.GetAvailableFieldNamesSorted()) 
{
    System.WriteLine($"{fieldName} =  + {agent.GetValue(fieldName)}");`
}
```

Please instantiate a new UserAgentAnalyzer as few times as possible because the initialization step for a full UserAgentAnalyzer (i.e. all fields) usually takes something in the range of 2-5 seconds. If you need multiple instances of the UserAgentAnalyzer then you MUST create a new Builder instance for each of those.

Note that not all fields are available after every parse. So be prepared to receive a 'null' if you extract a specific name.
# Using the analyzer in .NET applications.
You can use this analyzer directly in your .Net based applications installing [this .nuget package](https://www.nuget.org/stats/packages/OrbintSoft.Yauaa.NetStandard).

and in your application you can use it as simple as this:

`UserAgentAnalyzer uaa = UserAgentAnalyzer`
            `.NewBuilder()`
            `.HideMatcherLoadStats()`
            `.WithCache(10000)`
            `.Build();`

`UserAgent agent = uaa.Parse("Mozilla/5.0 (Windows; U; Windows NT 5.1; en-US; rv:1.8.1.11) Gecko/20071127 Firefox/2.0.0.11");`

`foreach (String fieldName in agent.GetAvailableFieldNamesSorted()) {`
    `System.Writeline($"{fieldName} =  + {agent.GetValue(fieldName)}");`
`}`
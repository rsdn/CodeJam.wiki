# BenchmarkHelpers.TryGetBenchmarkReport Method 
 

Returns the report for the benchmark or `null` if there's no report.

**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Helpers">BenchmarkDotNet.Helpers</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static BenchmarkReport TryGetBenchmarkReport(
	this Summary summary,
	Benchmark benchmark
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function TryGetBenchmarkReport ( 
	summary As Summary,
	benchmark As Benchmark
) As BenchmarkReport
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member TryGetBenchmarkReport : 
        summary : Summary * 
        benchmark : Benchmark -> BenchmarkReport 

```


#### Parameters
&nbsp;<dl><dt>summary</dt><dd>Type: Summary<br />Summary for the run.</dd><dt>benchmark</dt><dd>Type: Benchmark<br />The benchmark.</dd></dl>

#### Return Value
Type: BenchmarkReport<br />The report for the benchmark or `null` if there's no report.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type Summary. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_BenchmarkDotNet_Helpers_BenchmarkHelpers">BenchmarkHelpers Class</a><br /><a href="N_BenchmarkDotNet_Helpers">BenchmarkDotNet.Helpers Namespace</a><br />
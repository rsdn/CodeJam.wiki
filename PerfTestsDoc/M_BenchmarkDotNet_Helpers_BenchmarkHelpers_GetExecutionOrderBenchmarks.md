# BenchmarkHelpers.GetExecutionOrderBenchmarks Method 
 

Returns benchmarks for the summary sorted by execution order.

**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Helpers">BenchmarkDotNet.Helpers</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<Benchmark> GetExecutionOrderBenchmarks(
	this Summary summary
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetExecutionOrderBenchmarks ( 
	summary As Summary
) As IEnumerable(Of Benchmark)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member GetExecutionOrderBenchmarks : 
        summary : Summary -> IEnumerable<Benchmark> 

```


#### Parameters
&nbsp;<dl><dt>summary</dt><dd>Type: Summary<br />Summary for the run.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Benchmark)<br />Benchmarks for the summary.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type Summary. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_BenchmarkDotNet_Helpers_BenchmarkHelpers">BenchmarkHelpers Class</a><br /><a href="N_BenchmarkDotNet_Helpers">BenchmarkDotNet.Helpers Namespace</a><br />
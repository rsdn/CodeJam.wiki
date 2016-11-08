# BenchmarkHelpers.GetJobs Method 
 

Returns jobs from the benchmarks.

**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Helpers">BenchmarkDotNet.Helpers</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static IOrderedEnumerable<IJob> GetJobs(
	this IEnumerable<Benchmark> benchmarks
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetJobs ( 
	benchmarks As IEnumerable(Of Benchmark)
) As IOrderedEnumerable(Of IJob)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member GetJobs : 
        benchmarks : IEnumerable<Benchmark> -> IOrderedEnumerable<IJob> 

```


#### Parameters
&nbsp;<dl><dt>benchmarks</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(Benchmark)<br />The benchmarks to select jobs from.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534852" target="_blank">IOrderedEnumerable</a>(IJob)<br />Jobs from the benchmarks.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Benchmark). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_BenchmarkDotNet_Helpers_BenchmarkHelpers">BenchmarkHelpers Class</a><br /><a href="N_BenchmarkDotNet_Helpers">BenchmarkDotNet.Helpers Namespace</a><br />
# BenchmarkHelpers.TryGetBaseline Method 
 

Returns the baseline for the benchmark.

**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Helpers">BenchmarkDotNet.Helpers</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static Benchmark TryGetBaseline(
	this Summary summary,
	Benchmark benchmark
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function TryGetBaseline ( 
	summary As Summary,
	benchmark As Benchmark
) As Benchmark
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member TryGetBaseline : 
        summary : Summary * 
        benchmark : Benchmark -> Benchmark 

```


#### Parameters
&nbsp;<dl><dt>summary</dt><dd>Type: Summary<br />Summary for the run.</dd><dt>benchmark</dt><dd>Type: Benchmark<br />The benchmark.</dd></dl>

#### Return Value
Type: Benchmark<br />Baseline for the benchmark

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type Summary. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_BenchmarkDotNet_Helpers_BenchmarkHelpers">BenchmarkHelpers Class</a><br /><a href="N_BenchmarkDotNet_Helpers">BenchmarkDotNet.Helpers Namespace</a><br />
# BenchmarkHelpers.GetBenchmarkTypes Method 
 

Get benchmark types defined in the assembly.

**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Helpers">BenchmarkDotNet.Helpers</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static Type[] GetBenchmarkTypes(
	Assembly assembly
)
```

**VB**<br />
``` VB
Public Shared Function GetBenchmarkTypes ( 
	assembly As Assembly
) As Type()
```

**F#**<br />
``` F#
static member GetBenchmarkTypes : 
        assembly : Assembly -> Type[] 

```


#### Parameters
&nbsp;<dl><dt>assembly</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/xbe1wdx9" target="_blank">System.Reflection.Assembly</a><br />The assembly to get benchmarks from.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>[]<br />Benchmark types from the assembly

## See Also


#### Reference
<a href="T_BenchmarkDotNet_Helpers_BenchmarkHelpers">BenchmarkHelpers Class</a><br /><a href="N_BenchmarkDotNet_Helpers">BenchmarkDotNet.Helpers Namespace</a><br />
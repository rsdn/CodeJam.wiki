# RunnableBenchmarkFactory.Create Method 
 

Creates the runnable benchmark.

**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Toolchains">BenchmarkDotNet.Toolchains</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static IRunnableBenchmark Create(
	Benchmark benchmark
)
```

**VB**<br />
``` VB
Public Shared Function Create ( 
	benchmark As Benchmark
) As IRunnableBenchmark
```

**F#**<br />
``` F#
static member Create : 
        benchmark : Benchmark -> IRunnableBenchmark 

```


#### Parameters
&nbsp;<dl><dt>benchmark</dt><dd>Type: Benchmark<br />Benchmark metadata.</dd></dl>

#### Return Value
Type: <a href="T_BenchmarkDotNet_Toolchains_IRunnableBenchmark">IRunnableBenchmark</a><br />An instance of runnable benchmark.

## See Also


#### Reference
<a href="T_BenchmarkDotNet_Toolchains_RunnableBenchmarkFactory">RunnableBenchmarkFactory Class</a><br /><a href="N_BenchmarkDotNet_Toolchains">BenchmarkDotNet.Toolchains Namespace</a><br />
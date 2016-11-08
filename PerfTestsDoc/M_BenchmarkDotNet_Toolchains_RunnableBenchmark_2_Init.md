# RunnableBenchmark(*TTarget*, *TResult*).Init Method 
 

Initializes the specified benchmark before <a href="M_BenchmarkDotNet_Toolchains_IRunnableBenchmark_Run">Run()</a> call.

**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Toolchains">BenchmarkDotNet.Toolchains</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public void Init(
	Benchmark benchmarkToRun,
	TextWriter output
)
```

**VB**<br />
``` VB
Public Sub Init ( 
	benchmarkToRun As Benchmark,
	output As TextWriter
)
```

**F#**<br />
``` F#
abstract Init : 
        benchmarkToRun : Benchmark * 
        output : TextWriter -> unit 
override Init : 
        benchmarkToRun : Benchmark * 
        output : TextWriter -> unit 
```


#### Parameters
&nbsp;<dl><dt>benchmarkToRun</dt><dd>Type: Benchmark<br />The benchmark that will be run.</dd><dt>output</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ywxh2328" target="_blank">System.IO.TextWriter</a><br />The writer to redirect the output.</dd></dl>

#### Implements
<a href="M_BenchmarkDotNet_Toolchains_IRunnableBenchmark_Init">IRunnableBenchmark.Init(Benchmark, TextWriter)</a><br />

## See Also


#### Reference
<a href="T_BenchmarkDotNet_Toolchains_RunnableBenchmark_2">RunnableBenchmark(TTarget, TResult) Class</a><br /><a href="N_BenchmarkDotNet_Toolchains">BenchmarkDotNet.Toolchains Namespace</a><br />
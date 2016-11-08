# InProcessBuilder.Build Method 
 

Builds the benchmark.

**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Toolchains_InProcess">BenchmarkDotNet.Toolchains.InProcess</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public BuildResult Build(
	GenerateResult generateResult,
	ILogger logger,
	Benchmark benchmark
)
```

**VB**<br />
``` VB
Public Function Build ( 
	generateResult As GenerateResult,
	logger As ILogger,
	benchmark As Benchmark
) As BuildResult
```

**F#**<br />
``` F#
abstract Build : 
        generateResult : GenerateResult * 
        logger : ILogger * 
        benchmark : Benchmark -> BuildResult 
override Build : 
        generateResult : GenerateResult * 
        logger : ILogger * 
        benchmark : Benchmark -> BuildResult 
```


#### Parameters
&nbsp;<dl><dt>generateResult</dt><dd>Type: GenerateResult<br />Generation result.</dd><dt>logger</dt><dd>Type: ILogger<br />The logger.</dd><dt>benchmark</dt><dd>Type: Benchmark<br />The benchmark.</dd></dl>

#### Return Value
Type: BuildResult<br />Build result.

#### Implements
IBuilder.Build(GenerateResult, ILogger, Benchmark)<br />

## See Also


#### Reference
<a href="T_BenchmarkDotNet_Toolchains_InProcess_InProcessBuilder">InProcessBuilder Class</a><br /><a href="N_BenchmarkDotNet_Toolchains_InProcess">BenchmarkDotNet.Toolchains.InProcess Namespace</a><br />
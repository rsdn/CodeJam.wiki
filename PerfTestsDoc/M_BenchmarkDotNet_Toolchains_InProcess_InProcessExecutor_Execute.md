# InProcessExecutor.Execute Method 
 

Executes the specified benchmark.

**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Toolchains_InProcess">BenchmarkDotNet.Toolchains.InProcess</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public ExecuteResult Execute(
	BuildResult buildResult,
	Benchmark benchmark,
	ILogger logger,
	IDiagnoser diagnoser = null
)
```

**VB**<br />
``` VB
Public Function Execute ( 
	buildResult As BuildResult,
	benchmark As Benchmark,
	logger As ILogger,
	Optional diagnoser As IDiagnoser = Nothing
) As ExecuteResult
```

**F#**<br />
``` F#
abstract Execute : 
        buildResult : BuildResult * 
        benchmark : Benchmark * 
        logger : ILogger * 
        ?diagnoser : IDiagnoser 
(* Defaults:
        let _diagnoser = defaultArg diagnoser null
*)
-> ExecuteResult 
override Execute : 
        buildResult : BuildResult * 
        benchmark : Benchmark * 
        logger : ILogger * 
        ?diagnoser : IDiagnoser 
(* Defaults:
        let _diagnoser = defaultArg diagnoser null
*)
-> ExecuteResult 
```


#### Parameters
&nbsp;<dl><dt>buildResult</dt><dd>Type: BuildResult<br />The build result.</dd><dt>benchmark</dt><dd>Type: Benchmark<br />The benchmark.</dd><dt>logger</dt><dd>Type: ILogger<br />The logger.</dd><dt>diagnoser (Optional)</dt><dd>Type: IDiagnoser<br />The diagnoser.</dd></dl>

#### Return Value
Type: ExecuteResult<br />Execution result.

#### Implements
IExecutor.Execute(BuildResult, Benchmark, ILogger, IDiagnoser)<br />

## See Also


#### Reference
<a href="T_BenchmarkDotNet_Toolchains_InProcess_InProcessExecutor">InProcessExecutor Class</a><br /><a href="N_BenchmarkDotNet_Toolchains_InProcess">BenchmarkDotNet.Toolchains.InProcess Namespace</a><br />
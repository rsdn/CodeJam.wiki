# InProcessGenerator.GenerateProject Method 
 

Generates the project for benchmark.

**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Toolchains_InProcess">BenchmarkDotNet.Toolchains.InProcess</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public GenerateResult GenerateProject(
	Benchmark benchmark,
	ILogger logger,
	string rootArtifactsFolderPath,
	IConfig config
)
```

**VB**<br />
``` VB
Public Function GenerateProject ( 
	benchmark As Benchmark,
	logger As ILogger,
	rootArtifactsFolderPath As String,
	config As IConfig
) As GenerateResult
```

**F#**<br />
``` F#
abstract GenerateProject : 
        benchmark : Benchmark * 
        logger : ILogger * 
        rootArtifactsFolderPath : string * 
        config : IConfig -> GenerateResult 
override GenerateProject : 
        benchmark : Benchmark * 
        logger : ILogger * 
        rootArtifactsFolderPath : string * 
        config : IConfig -> GenerateResult 
```


#### Parameters
&nbsp;<dl><dt>benchmark</dt><dd>Type: Benchmark<br />The benchmark.</dd><dt>logger</dt><dd>Type: ILogger<br />The logger.</dd><dt>rootArtifactsFolderPath</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The root artifacts folder path.</dd><dt>config</dt><dd>Type: IConfig<br />The config for benchmark.</dd></dl>

#### Return Value
Type: GenerateResult<br />Generation result.

#### Implements
IGenerator.GenerateProject(Benchmark, ILogger, String, IConfig)<br />

## See Also


#### Reference
<a href="T_BenchmarkDotNet_Toolchains_InProcess_InProcessGenerator">InProcessGenerator Class</a><br /><a href="N_BenchmarkDotNet_Toolchains_InProcess">BenchmarkDotNet.Toolchains.InProcess Namespace</a><br />
# InProcessToolchain.IsSupported Method 
 

Determines whether the specified benchmark is supported.

**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Toolchains_InProcess">BenchmarkDotNet.Toolchains.InProcess</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public bool IsSupported(
	Benchmark benchmark,
	ILogger logger
)
```

**VB**<br />
``` VB
Public Function IsSupported ( 
	benchmark As Benchmark,
	logger As ILogger
) As Boolean
```

**F#**<br />
``` F#
abstract IsSupported : 
        benchmark : Benchmark * 
        logger : ILogger -> bool 
override IsSupported : 
        benchmark : Benchmark * 
        logger : ILogger -> bool 
```


#### Parameters
&nbsp;<dl><dt>benchmark</dt><dd>Type: Benchmark<br />The benchmark.</dd><dt>logger</dt><dd>Type: ILogger<br />The logger.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the benchmark can be run with the toolchain.

#### Implements
IToolchain.IsSupported(Benchmark, ILogger)<br />

## See Also


#### Reference
<a href="T_BenchmarkDotNet_Toolchains_InProcess_InProcessToolchain">InProcessToolchain Class</a><br /><a href="N_BenchmarkDotNet_Toolchains_InProcess">BenchmarkDotNet.Toolchains.InProcess Namespace</a><br />
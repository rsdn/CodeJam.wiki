# ReadOnlyConfig.GetDiagnosers Method 
 

Get benchmark diagnosers.

**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Configs">BenchmarkDotNet.Configs</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public IEnumerable<IDiagnoser> GetDiagnosers()
```

**VB**<br />
``` VB
Public Function GetDiagnosers As IEnumerable(Of IDiagnoser)
```

**F#**<br />
``` F#
abstract GetDiagnosers : unit -> IEnumerable<IDiagnoser> 
override GetDiagnosers : unit -> IEnumerable<IDiagnoser> 
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(IDiagnoser)<br />Benchmark diagnosers.

#### Implements
IConfig.GetDiagnosers()<br />

## See Also


#### Reference
<a href="T_BenchmarkDotNet_Configs_ReadOnlyConfig">ReadOnlyConfig Class</a><br /><a href="N_BenchmarkDotNet_Configs">BenchmarkDotNet.Configs Namespace</a><br />
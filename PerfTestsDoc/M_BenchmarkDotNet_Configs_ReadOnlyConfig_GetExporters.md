# ReadOnlyConfig.GetExporters Method 
 

Get benchmark exporters.

**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Configs">BenchmarkDotNet.Configs</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public IEnumerable<IExporter> GetExporters()
```

**VB**<br />
``` VB
Public Function GetExporters As IEnumerable(Of IExporter)
```

**F#**<br />
``` F#
abstract GetExporters : unit -> IEnumerable<IExporter> 
override GetExporters : unit -> IEnumerable<IExporter> 
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(IExporter)<br />Benchmark exporters.

#### Implements
IConfig.GetExporters()<br />

## See Also


#### Reference
<a href="T_BenchmarkDotNet_Configs_ReadOnlyConfig">ReadOnlyConfig Class</a><br /><a href="N_BenchmarkDotNet_Configs">BenchmarkDotNet.Configs Namespace</a><br />
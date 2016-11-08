# ReadOnlyConfig.GetAnalysers Method 
 

Get benchmark analysers.

**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Configs">BenchmarkDotNet.Configs</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public IEnumerable<IAnalyser> GetAnalysers()
```

**VB**<br />
``` VB
Public Function GetAnalysers As IEnumerable(Of IAnalyser)
```

**F#**<br />
``` F#
abstract GetAnalysers : unit -> IEnumerable<IAnalyser> 
override GetAnalysers : unit -> IEnumerable<IAnalyser> 
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(IAnalyser)<br />Benchmark analysers.

#### Implements
IConfig.GetAnalysers()<br />

## See Also


#### Reference
<a href="T_BenchmarkDotNet_Configs_ReadOnlyConfig">ReadOnlyConfig Class</a><br /><a href="N_BenchmarkDotNet_Configs">BenchmarkDotNet.Configs Namespace</a><br />
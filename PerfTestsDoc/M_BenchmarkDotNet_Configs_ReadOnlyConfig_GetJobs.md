# ReadOnlyConfig.GetJobs Method 
 

Get benchmark jobs.

**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Configs">BenchmarkDotNet.Configs</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public IEnumerable<IJob> GetJobs()
```

**VB**<br />
``` VB
Public Function GetJobs As IEnumerable(Of IJob)
```

**F#**<br />
``` F#
abstract GetJobs : unit -> IEnumerable<IJob> 
override GetJobs : unit -> IEnumerable<IJob> 
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(IJob)<br />Benchmark jobs.

#### Implements
IConfig.GetJobs()<br />

## See Also


#### Reference
<a href="T_BenchmarkDotNet_Configs_ReadOnlyConfig">ReadOnlyConfig Class</a><br /><a href="N_BenchmarkDotNet_Configs">BenchmarkDotNet.Configs Namespace</a><br />
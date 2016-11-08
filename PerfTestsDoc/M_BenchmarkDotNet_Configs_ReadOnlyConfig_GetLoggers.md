# ReadOnlyConfig.GetLoggers Method 
 

Get benchmark loggers.

**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Configs">BenchmarkDotNet.Configs</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public IEnumerable<ILogger> GetLoggers()
```

**VB**<br />
``` VB
Public Function GetLoggers As IEnumerable(Of ILogger)
```

**F#**<br />
``` F#
abstract GetLoggers : unit -> IEnumerable<ILogger> 
override GetLoggers : unit -> IEnumerable<ILogger> 
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(ILogger)<br />Benchmark loggers.

#### Implements
IConfig.GetLoggers()<br />

## See Also


#### Reference
<a href="T_BenchmarkDotNet_Configs_ReadOnlyConfig">ReadOnlyConfig Class</a><br /><a href="N_BenchmarkDotNet_Configs">BenchmarkDotNet.Configs Namespace</a><br />
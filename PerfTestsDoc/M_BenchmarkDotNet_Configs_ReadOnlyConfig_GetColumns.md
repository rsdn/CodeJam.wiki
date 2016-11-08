# ReadOnlyConfig.GetColumns Method 
 

Get benchmark columns.

**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Configs">BenchmarkDotNet.Configs</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public IEnumerable<IColumn> GetColumns()
```

**VB**<br />
``` VB
Public Function GetColumns As IEnumerable(Of IColumn)
```

**F#**<br />
``` F#
abstract GetColumns : unit -> IEnumerable<IColumn> 
override GetColumns : unit -> IEnumerable<IColumn> 
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(IColumn)<br />Benchmark columns.

#### Implements
IConfig.GetColumns()<br />

## See Also


#### Reference
<a href="T_BenchmarkDotNet_Configs_ReadOnlyConfig">ReadOnlyConfig Class</a><br /><a href="N_BenchmarkDotNet_Configs">BenchmarkDotNet.Configs Namespace</a><br />
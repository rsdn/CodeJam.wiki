# ReadOnlyConfig.GetValidators Method 
 

Get benchmark validators.

**Namespace:**&nbsp;<a href="N_BenchmarkDotNet_Configs">BenchmarkDotNet.Configs</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public IEnumerable<IValidator> GetValidators()
```

**VB**<br />
``` VB
Public Function GetValidators As IEnumerable(Of IValidator)
```

**F#**<br />
``` F#
abstract GetValidators : unit -> IEnumerable<IValidator> 
override GetValidators : unit -> IEnumerable<IValidator> 
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(IValidator)<br />Benchmark validators.

#### Implements
IConfig.GetValidators()<br />

## See Also


#### Reference
<a href="T_BenchmarkDotNet_Configs_ReadOnlyConfig">ReadOnlyConfig Class</a><br /><a href="N_BenchmarkDotNet_Configs">BenchmarkDotNet.Configs Namespace</a><br />
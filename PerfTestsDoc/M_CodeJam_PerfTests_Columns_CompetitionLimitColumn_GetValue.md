# CompetitionLimitColumn.GetValue Method 
 

Returns value for the column.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Columns">CodeJam.PerfTests.Columns</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public string GetValue(
	Summary summary,
	Benchmark benchmark
)
```

**VB**<br />
``` VB
Public Function GetValue ( 
	summary As Summary,
	benchmark As Benchmark
) As String
```

**F#**<br />
``` F#
abstract GetValue : 
        summary : Summary * 
        benchmark : Benchmark -> string 
override GetValue : 
        summary : Summary * 
        benchmark : Benchmark -> string 
```

<br />

#### Parameters
&nbsp;<dl><dt>summary</dt><dd>Type: Summary<br />Summary for the run.</dd><dt>benchmark</dt><dd>Type: Benchmark<br />The benchmark.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />Metric value (upper or lower boundary) for the benchmark.

#### Implements
IColumn.GetValue(Summary, Benchmark)<br />

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Columns_CompetitionLimitColumn">CompetitionLimitColumn Class</a><br /><a href="N_CodeJam_PerfTests_Columns">CodeJam.PerfTests.Columns Namespace</a><br />
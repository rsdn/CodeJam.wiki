# CompetitionLimitColumn.IsAvailable Method 
 

Can provide values for the specified summary.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Columns">CodeJam.PerfTests.Columns</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public bool IsAvailable(
	Summary summary
)
```

**VB**<br />
``` VB
Public Function IsAvailable ( 
	summary As Summary
) As Boolean
```

**F#**<br />
``` F#
abstract IsAvailable : 
        summary : Summary -> bool 
override IsAvailable : 
        summary : Summary -> bool 
```

<br />

#### Parameters
&nbsp;<dl><dt>summary</dt><dd>Type: Summary<br />Summary for the run.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if can provide values for the specified summary.

#### Implements
IColumn.IsAvailable(Summary)<br />

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Columns_CompetitionLimitColumn">CompetitionLimitColumn Class</a><br /><a href="N_CodeJam_PerfTests_Columns">CodeJam.PerfTests.Columns Namespace</a><br />
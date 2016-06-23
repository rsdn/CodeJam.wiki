# Convert(*TFrom*, *TTo*).Expression Property 
 _**\[This is preliminary documentation and is subject to change.\]**_

Represents an expression that converts a value of <i>TFrom</i> type to <i>TTo</i> type.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static Expression<Func<TFrom, TTo>> Expression { get; set; }
```

**VB**<br />
``` VB
Public Shared Property Expression As Expression(Of Func(Of TFrom, TTo))
	Get
	Set
```

**F#**<br />
``` F#
static member Expression : Expression<Func<'TFrom, 'TTo>> with get, set

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(<a href="T_CodeJam_Mapping_Convert_2">*TFrom*</a>, <a href="T_CodeJam_Mapping_Convert_2">*TTo*</a>))

## See Also


#### Reference
<a href="T_CodeJam_Mapping_Convert_2">Convert(TFrom, TTo) Class</a><br /><a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />
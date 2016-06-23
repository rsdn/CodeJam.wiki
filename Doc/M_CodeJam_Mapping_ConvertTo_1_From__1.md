# ConvertTo(*TTo*).From(*TFrom*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Converts an object from the <i>TFrom</i> type to the <i>TTo</i>.

**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static TTo From<TFrom>(
	TFrom o
)

```

**VB**<br />
``` VB
Public Shared Function From(Of TFrom) ( 
	o As TFrom
) As TTo
```

**F#**<br />
``` F#
static member From : 
        o : 'TFrom -> 'TTo 

```


#### Parameters
&nbsp;<dl><dt>o</dt><dd>Type: *TFrom*<br />An object to convert.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TFrom</dt><dd /></dl>

#### Return Value
Type: <a href="T_CodeJam_Mapping_ConvertTo_1">*TTo*</a><br />Converted object.

## Examples
ConvertTo<int>.From("123");

## See Also


#### Reference
<a href="T_CodeJam_Mapping_ConvertTo_1">ConvertTo(TTo) Class</a><br /><a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />
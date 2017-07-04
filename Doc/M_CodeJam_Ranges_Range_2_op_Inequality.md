# Range(*T*, *TKey*).Inequality Operator 
 

Implements the operator !=.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static bool operator !=(
	Range<T, TKey> range1,
	Range<T, TKey> range2
)
```

**VB**<br />
``` VB
Public Shared Operator <> ( 
	range1 As Range(Of T, TKey),
	range2 As Range(Of T, TKey)
) As Boolean
```

**F#**<br />
``` F#
static let inline (<>)
        range1 : Range<'T, 'TKey> * 
        range2 : Range<'T, 'TKey>  : bool
```


#### Parameters
&nbsp;<dl><dt>range1</dt><dd>Type: <a href="T_CodeJam_Ranges_Range_2">CodeJam.Ranges.Range</a>(<a href="T_CodeJam_Ranges_Range_2">*T*</a>, <a href="T_CodeJam_Ranges_Range_2">*TKey*</a>)<br />The range1.</dd><dt>range2</dt><dd>Type: <a href="T_CodeJam_Ranges_Range_2">CodeJam.Ranges.Range</a>(<a href="T_CodeJam_Ranges_Range_2">*T*</a>, <a href="T_CodeJam_Ranges_Range_2">*TKey*</a>)<br />The range2.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`True`, if ranges are not equal.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_Range_2">Range(T, TKey) Structure</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />
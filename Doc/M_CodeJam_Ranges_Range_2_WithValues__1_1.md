# Range(*T*, *TKey*).WithValues(*T2*) Method (Func(*T*, *T2*), Func(*T*, *T2*))
 

Updates the values of the boundaries of the range.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public Range<T2, TKey> WithValues<T2>(
	Func<T, T2> fromValueSelector,
	Func<T, T2> toValueSelector
)

```

**VB**<br />
``` VB
Public Function WithValues(Of T2) ( 
	fromValueSelector As Func(Of T, T2),
	toValueSelector As Func(Of T, T2)
) As Range(Of T2, TKey)
```

**F#**<br />
``` F#
member WithValues : 
        fromValueSelector : Func<'T, 'T2> * 
        toValueSelector : Func<'T, 'T2> -> Range<'T2, 'TKey> 

```


#### Parameters
&nbsp;<dl><dt>fromValueSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_CodeJam_Ranges_Range_2">*T*</a>, *T2*)<br />Callback to obtain a new value for the From boundary. Used if boundary has a value.</dd><dt>toValueSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_CodeJam_Ranges_Range_2">*T*</a>, *T2*)<br />Callback to obtain a new value for the To boundary. Used if boundary has a value.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T2</dt><dd>The type of new range values.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_Range_2">Range</a>(*T2*, <a href="T_CodeJam_Ranges_Range_2">*TKey*</a>)<br />A range with new values.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_Range_2">Range(T, TKey) Structure</a><br /><a href="Overload_CodeJam_Ranges_Range_2_WithValues">WithValues Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />
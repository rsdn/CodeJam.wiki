# CompositeRange(*T*, *TKey*).WithValues(*T2*) Method (Func(*T*, *T2*))
 

Creates a new composite range with the key specified.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public CompositeRange<T2, TKey> WithValues<T2>(
	Func<T, T2> newValueSelector
)

```

**VB**<br />
``` VB
Public Function WithValues(Of T2) ( 
	newValueSelector As Func(Of T, T2)
) As CompositeRange(Of T2, TKey)
```

**F#**<br />
``` F#
member WithValues : 
        newValueSelector : Func<'T, 'T2> -> CompositeRange<'T2, 'TKey> 

```


#### Parameters
&nbsp;<dl><dt>newValueSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_CodeJam_Ranges_CompositeRange_2">*T*</a>, *T2*)<br />The value of the new key.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T2</dt><dd>The type of new range values.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange</a>(*T2*, <a href="T_CodeJam_Ranges_CompositeRange_2">*TKey*</a>)<br />A new composite range with the key specified.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange(T, TKey) Structure</a><br /><a href="Overload_CodeJam_Ranges_CompositeRange_2_WithValues">WithValues Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />
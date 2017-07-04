# CompositeRangeExtensions.WithValues(*T*, *TKey*, *T2*) Method (CompositeRange(*T*, *TKey*), Func(*T*, *T2*), Func(*T*, *T2*))
 

Creates a new composite range with the key specified.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static CompositeRange<T2, TKey> WithValues<T, TKey, T2>(
	this CompositeRange<T, TKey> compositeRange,
	Func<T, T2> fromValueSelector,
	Func<T, T2> toValueSelector
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function WithValues(Of T, TKey, T2) ( 
	compositeRange As CompositeRange(Of T, TKey),
	fromValueSelector As Func(Of T, T2),
	toValueSelector As Func(Of T, T2)
) As CompositeRange(Of T2, TKey)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member WithValues : 
        compositeRange : CompositeRange<'T, 'TKey> * 
        fromValueSelector : Func<'T, 'T2> * 
        toValueSelector : Func<'T, 'T2> -> CompositeRange<'T2, 'TKey> 

```


#### Parameters
&nbsp;<dl><dt>compositeRange</dt><dd>Type: <a href="T_CodeJam_Ranges_CompositeRange_2">CodeJam.Ranges.CompositeRange</a>(*T*, *TKey*)<br />The source range.</dd><dt>fromValueSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*T*, *T2*)<br />Callback to obtain a new value for the From boundary. Used if boundary has a value.</dd><dt>toValueSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*T*, *T2*)<br />Callback to obtain a new value for the To boundary. Used if boundary has a value.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the range values.</dd><dt>TKey</dt><dd>The type of the range key</dd><dt>T2</dt><dd>The type of new range values.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange</a>(*T2*, *TKey*)<br />A new composite range with the key specified.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange</a>(*T*, *TKey*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions Class</a><br /><a href="Overload_CodeJam_Ranges_CompositeRangeExtensions_WithValues">WithValues Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />
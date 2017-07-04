# CompositeRangeExtensions.ToCompositeRange(*TSource*, *T*, *TKey*) Method (IEnumerable(*TSource*), Func(*TSource*, *T*), Func(*TSource*, *T*), Func(*TSource*, *TKey*))
 

Converts sequence of elements to the composite range.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static CompositeRange<T, TKey> ToCompositeRange<TSource, T, TKey>(
	this IEnumerable<TSource> source,
	Func<TSource, T> fromValueSelector,
	Func<TSource, T> toValueSelector,
	Func<TSource, TKey> keySelector
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function ToCompositeRange(Of TSource, T, TKey) ( 
	source As IEnumerable(Of TSource),
	fromValueSelector As Func(Of TSource, T),
	toValueSelector As Func(Of TSource, T),
	keySelector As Func(Of TSource, TKey)
) As CompositeRange(Of T, TKey)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member ToCompositeRange : 
        source : IEnumerable<'TSource> * 
        fromValueSelector : Func<'TSource, 'T> * 
        toValueSelector : Func<'TSource, 'T> * 
        keySelector : Func<'TSource, 'TKey> -> CompositeRange<'T, 'TKey> 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*TSource*)<br />Original collection.</dd><dt>fromValueSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TSource*, *T*)<br />Callback to obtain a value for the From boundary.</dd><dt>toValueSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TSource*, *T*)<br />Callback to obtain a value for the To boundary.</dd><dt>keySelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TSource*, *TKey*)<br />Callback to obtain a value for the range key.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>The type of the values in original collection.</dd><dt>T</dt><dd>The type of the range values.</dd><dt>TKey</dt><dd>The type of the range key</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange</a>(*T*, *TKey*)<br />A new composite range with keys filled from the original collection.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TSource*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions Class</a><br /><a href="Overload_CodeJam_Ranges_CompositeRangeExtensions_ToCompositeRange">ToCompositeRange Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />
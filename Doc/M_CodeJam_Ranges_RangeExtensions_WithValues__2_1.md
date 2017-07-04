# RangeExtensions.WithValues(*T*, *T2*) Method (Range(*T*), Func(*T*, *T2*), Func(*T*, *T2*))
 

Updates the values of the boundaries of the range.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static Range<T2> WithValues<T, T2>(
	this Range<T> range,
	Func<T, T2> fromValueSelector,
	Func<T, T2> toValueSelector
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function WithValues(Of T, T2) ( 
	range As Range(Of T),
	fromValueSelector As Func(Of T, T2),
	toValueSelector As Func(Of T, T2)
) As Range(Of T2)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member WithValues : 
        range : Range<'T> * 
        fromValueSelector : Func<'T, 'T2> * 
        toValueSelector : Func<'T, 'T2> -> Range<'T2> 

```


#### Parameters
&nbsp;<dl><dt>range</dt><dd>Type: <a href="T_CodeJam_Ranges_Range_1">CodeJam.Ranges.Range</a>(*T*)<br />The source range.</dd><dt>fromValueSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*T*, *T2*)<br />Callback to obtain a new value for the From boundary. Used if boundary has a value.</dd><dt>toValueSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*T*, *T2*)<br />Callback to obtain a new value for the To boundary. Used if boundary has a value.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the range values.</dd><dt>T2</dt><dd>The type of new range values.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_Range_1">Range</a>(*T2*)<br />A range with new values.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_Ranges_Range_1">Range</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions Class</a><br /><a href="Overload_CodeJam_Ranges_RangeExtensions_WithValues">WithValues Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />
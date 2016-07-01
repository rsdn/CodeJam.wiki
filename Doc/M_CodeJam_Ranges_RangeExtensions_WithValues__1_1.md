# RangeExtensions.WithValues(*T*) Method (Range(*T*), Func(*T*, *T*), Func(*T*, *T*))
 

Updates the values of the boundaries of the range.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static Range<T> WithValues<T>(
	this Range<T> range,
	Func<T, T> fromValueSelector,
	Func<T, T> toValueSelector
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function WithValues(Of T) ( 
	range As Range(Of T),
	fromValueSelector As Func(Of T, T),
	toValueSelector As Func(Of T, T)
) As Range(Of T)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member WithValues : 
        range : Range<'T> * 
        fromValueSelector : Func<'T, 'T> * 
        toValueSelector : Func<'T, 'T> -> Range<'T> 

```


#### Parameters
&nbsp;<dl><dt>range</dt><dd>Type: <a href="T_CodeJam_Ranges_Range_1">CodeJam.Ranges.Range</a>(*T*)<br />The source range.</dd><dt>fromValueSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*T*, *T*)<br />Callback to obtain a new value for the From boundary. Used if boundary has a value.</dd><dt>toValueSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*T*, *T*)<br />Callback to obtain a new value for the To boundary. Used if boundary has a value.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the range values.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_Range_1">Range</a>(*T*)<br />A range with new values.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_Ranges_Range_1">Range</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions Class</a><br /><a href="Overload_CodeJam_Ranges_RangeExtensions_WithValues">WithValues Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />
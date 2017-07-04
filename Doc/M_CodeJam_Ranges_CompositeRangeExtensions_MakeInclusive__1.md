# CompositeRangeExtensions.MakeInclusive(*T*) Method (CompositeRange(*T*), Func(*T*, *T*), Func(*T*, *T*))
 

Replaces exclusive boundaries with inclusive ones with the values from the selector callbacks

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static CompositeRange<T> MakeInclusive<T>(
	this CompositeRange<T> compositeRange,
	Func<T, T> fromValueSelector,
	Func<T, T> toValueSelector
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function MakeInclusive(Of T) ( 
	compositeRange As CompositeRange(Of T),
	fromValueSelector As Func(Of T, T),
	toValueSelector As Func(Of T, T)
) As CompositeRange(Of T)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member MakeInclusive : 
        compositeRange : CompositeRange<'T> * 
        fromValueSelector : Func<'T, 'T> * 
        toValueSelector : Func<'T, 'T> -> CompositeRange<'T> 

```


#### Parameters
&nbsp;<dl><dt>compositeRange</dt><dd>Type: <a href="T_CodeJam_Ranges_CompositeRange_1">CodeJam.Ranges.CompositeRange</a>(*T*)<br />The source range.</dd><dt>fromValueSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*T*, *T*)<br />Callback to obtain a new value for the From boundary. Used if the boundary is exclusive.</dd><dt>toValueSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*T*, *T*)<br />Callback to obtain a new value for the To boundary. Used if the boundary is exclusive.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the range values.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_CompositeRange_1">CompositeRange</a>(*T*)<br />A range with inclusive boundaries.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_Ranges_CompositeRange_1">CompositeRange</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions Class</a><br /><a href="Overload_CodeJam_Ranges_CompositeRangeExtensions_MakeInclusive">MakeInclusive Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />
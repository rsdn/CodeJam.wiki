# CompositeRangeExtensions.ToCompositeRange(*T*) Method (IEnumerable(Range(*T*)))
 

Converts sequence of elements to the composite range.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static CompositeRange<T> ToCompositeRange<T>(
	this IEnumerable<Range<T>> ranges
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function ToCompositeRange(Of T) ( 
	ranges As IEnumerable(Of Range(Of T))
) As CompositeRange(Of T)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member ToCompositeRange : 
        ranges : IEnumerable<Range<'T>> -> CompositeRange<'T> 

```


#### Parameters
&nbsp;<dl><dt>ranges</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_CodeJam_Ranges_Range_1">Range</a>(*T*))<br />The ranges.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the range values.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_CompositeRange_1">CompositeRange</a>(*T*)<br />A new composite range.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_CodeJam_Ranges_Range_1">Range</a>(*T*)). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions Class</a><br /><a href="Overload_CodeJam_Ranges_CompositeRangeExtensions_ToCompositeRange">ToCompositeRange Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />
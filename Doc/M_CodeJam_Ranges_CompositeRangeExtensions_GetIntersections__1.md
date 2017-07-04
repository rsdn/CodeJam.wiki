# CompositeRangeExtensions.GetIntersections(*T*) Method (CompositeRange(*T*))
 

Returns all range intersections from the composite range.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<RangeIntersection<T>> GetIntersections<T>(
	this CompositeRange<T> compositeRange
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetIntersections(Of T) ( 
	compositeRange As CompositeRange(Of T)
) As IEnumerable(Of RangeIntersection(Of T))
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member GetIntersections : 
        compositeRange : CompositeRange<'T> -> IEnumerable<RangeIntersection<'T>> 

```


#### Parameters
&nbsp;<dl><dt>compositeRange</dt><dd>Type: <a href="T_CodeJam_Ranges_CompositeRange_1">CodeJam.Ranges.CompositeRange</a>(*T*)<br />The source range.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the range values.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_CodeJam_Ranges_RangeIntersection_1">RangeIntersection</a>(*T*))<br />All range intersections from the composite range.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_Ranges_CompositeRange_1">CompositeRange</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions Class</a><br /><a href="Overload_CodeJam_Ranges_CompositeRangeExtensions_GetIntersections">GetIntersections Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />
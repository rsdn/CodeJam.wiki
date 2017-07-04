# CompositeRangeExtensions.GetIntersection(*T*) Method (CompositeRange(*T*), *T*, *T*)
 

Returns ranges that has intersections with passed range.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static RangeIntersection<T> GetIntersection<T>(
	this CompositeRange<T> compositeRange,
	T from,
	T to
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetIntersection(Of T) ( 
	compositeRange As CompositeRange(Of T),
	from As T,
	to As T
) As RangeIntersection(Of T)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member GetIntersection : 
        compositeRange : CompositeRange<'T> * 
        from : 'T * 
        to : 'T -> RangeIntersection<'T> 

```


#### Parameters
&nbsp;<dl><dt>compositeRange</dt><dd>Type: <a href="T_CodeJam_Ranges_CompositeRange_1">CodeJam.Ranges.CompositeRange</a>(*T*)<br />The source range.</dd><dt>from</dt><dd>Type: *T*<br />The boundary From value of the range to check.</dd><dt>to</dt><dd>Type: *T*<br />The boundary To value of the range to check.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the range values.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_RangeIntersection_1">RangeIntersection</a>(*T*)<br />Ranges that has intersections with passed range.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_Ranges_CompositeRange_1">CompositeRange</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions Class</a><br /><a href="Overload_CodeJam_Ranges_CompositeRangeExtensions_GetIntersection">GetIntersection Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />
# CompositeRangeExtensions.GetIntersection(*T*, *TKey*) Method (CompositeRange(*T*, *TKey*), Range(*T*))
 

Returns ranges that has intersections with passed range.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static RangeIntersection<T, TKey> GetIntersection<T, TKey>(
	this CompositeRange<T, TKey> compositeRange,
	Range<T> other
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetIntersection(Of T, TKey) ( 
	compositeRange As CompositeRange(Of T, TKey),
	other As Range(Of T)
) As RangeIntersection(Of T, TKey)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member GetIntersection : 
        compositeRange : CompositeRange<'T, 'TKey> * 
        other : Range<'T> -> RangeIntersection<'T, 'TKey> 

```


#### Parameters
&nbsp;<dl><dt>compositeRange</dt><dd>Type: <a href="T_CodeJam_Ranges_CompositeRange_2">CodeJam.Ranges.CompositeRange</a>(*T*, *TKey*)<br />The source range.</dd><dt>other</dt><dd>Type: <a href="T_CodeJam_Ranges_Range_1">CodeJam.Ranges.Range</a>(*T*)<br />The range to check.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the range values.</dd><dt>TKey</dt><dd>The type of the range key</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_RangeIntersection_2">RangeIntersection</a>(*T*, *TKey*)<br />Ranges that has intersections with passed range.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange</a>(*T*, *TKey*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions Class</a><br /><a href="Overload_CodeJam_Ranges_CompositeRangeExtensions_GetIntersection">GetIntersection Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />
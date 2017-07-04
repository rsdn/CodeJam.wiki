# RangeExtensions.StartsAfter(*T*, *TKey*) Method (Range(*T*, *TKey*), RangeBoundaryFrom(*T*))
 

Determines whether the range starts after the boundary specified.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static bool StartsAfter<T, TKey>(
	this Range<T, TKey> range,
	RangeBoundaryFrom<T> other
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function StartsAfter(Of T, TKey) ( 
	range As Range(Of T, TKey),
	other As RangeBoundaryFrom(Of T)
) As Boolean
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member StartsAfter : 
        range : Range<'T, 'TKey> * 
        other : RangeBoundaryFrom<'T> -> bool 

```


#### Parameters
&nbsp;<dl><dt>range</dt><dd>Type: <a href="T_CodeJam_Ranges_Range_2">CodeJam.Ranges.Range</a>(*T*, *TKey*)<br />The source range.</dd><dt>other</dt><dd>Type: <a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">CodeJam.Ranges.RangeBoundaryFrom</a>(*T*)<br />The boundary to check.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the range values.</dd><dt>TKey</dt><dd>The type of the range key</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true`, if the range starts after the boundary.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_Ranges_Range_2">Range</a>(*T*, *TKey*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions Class</a><br /><a href="Overload_CodeJam_Ranges_RangeExtensions_StartsAfter">StartsAfter Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />
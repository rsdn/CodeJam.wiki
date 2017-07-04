# RangeExtensions.HasIntersection(*T*, *TKey*, *TRange*) Method (Range(*T*, *TKey*), *TRange*)
 

Determines whether the range has intersection with another range.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static bool HasIntersection<T, TKey, TRange>(
	this Range<T, TKey> range,
	TRange other
)
where TRange : Object, IRange<T>

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function HasIntersection(Of T, TKey, TRange As {Object, IRange(Of T)}) ( 
	range As Range(Of T, TKey),
	other As TRange
) As Boolean
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member HasIntersection : 
        range : Range<'T, 'TKey> * 
        other : 'TRange -> bool  when 'TRange : Object and IRange<'T>

```


#### Parameters
&nbsp;<dl><dt>range</dt><dd>Type: <a href="T_CodeJam_Ranges_Range_2">CodeJam.Ranges.Range</a>(*T*, *TKey*)<br />The source range.</dd><dt>other</dt><dd>Type: *TRange*<br />The range to check.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the range values.</dd><dt>TKey</dt><dd>The type of the range key</dd><dt>TRange</dt><dd>The type of another range.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true`, if the range has intersection with another range.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_Ranges_Range_2">Range</a>(*T*, *TKey*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions Class</a><br /><a href="Overload_CodeJam_Ranges_RangeExtensions_HasIntersection">HasIntersection Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />
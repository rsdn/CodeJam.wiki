# RangeExtensions.Intersect(*T*, *TRange*) Method (Range(*T*), *TRange*)
 

Returns an intersection of the the ranges.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static Range<T> Intersect<T, TRange>(
	this Range<T> range,
	TRange other
)
where TRange : Object, IRange<T>

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Intersect(Of T, TRange As {Object, IRange(Of T)}) ( 
	range As Range(Of T),
	other As TRange
) As Range(Of T)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Intersect : 
        range : Range<'T> * 
        other : 'TRange -> Range<'T>  when 'TRange : Object and IRange<'T>

```


#### Parameters
&nbsp;<dl><dt>range</dt><dd>Type: <a href="T_CodeJam_Ranges_Range_1">CodeJam.Ranges.Range</a>(*T*)<br />The source range.</dd><dt>other</dt><dd>Type: *TRange*<br />The range to intersect with.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the range values.</dd><dt>TRange</dt><dd>The type of another range.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_Range_1">Range</a>(*T*)<br />An intersection range or empty range if the ranges do not intersect.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_Ranges_Range_1">Range</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions Class</a><br /><a href="Overload_CodeJam_Ranges_RangeExtensions_Intersect">Intersect Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />
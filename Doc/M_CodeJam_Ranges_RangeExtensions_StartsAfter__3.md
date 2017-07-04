# RangeExtensions.StartsAfter(*T*, *TKey*, *TRange*) Method (*TRange*, Range(*T*, *TKey*))
 

Determines whether the range starts after the range specified.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static bool StartsAfter<T, TKey, TRange>(
	this TRange range,
	Range<T, TKey> other
)
where TRange : Object, IRange<T>

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function StartsAfter(Of T, TKey, TRange As {Object, IRange(Of T)}) ( 
	range As TRange,
	other As Range(Of T, TKey)
) As Boolean
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member StartsAfter : 
        range : 'TRange * 
        other : Range<'T, 'TKey> -> bool  when 'TRange : Object and IRange<'T>

```


#### Parameters
&nbsp;<dl><dt>range</dt><dd>Type: *TRange*<br />The source range.</dd><dt>other</dt><dd>Type: <a href="T_CodeJam_Ranges_Range_2">CodeJam.Ranges.Range</a>(*T*, *TKey*)<br />The range to check.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the range values.</dd><dt>TKey</dt><dd>The type of the range key</dd><dt>TRange</dt><dd>The type of the range.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true`, if the range starts after another range.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions Class</a><br /><a href="Overload_CodeJam_Ranges_RangeExtensions_StartsAfter">StartsAfter Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />
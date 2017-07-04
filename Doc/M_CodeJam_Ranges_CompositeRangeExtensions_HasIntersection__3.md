# CompositeRangeExtensions.HasIntersection(*T*, *TKey*, *TKey2*) Method (CompositeRange(*T*, *TKey*), Range(*T*, *TKey2*))
 

Determines whether the composite range has intersection with another range.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static bool HasIntersection<T, TKey, TKey2>(
	this CompositeRange<T, TKey> compositeRange,
	Range<T, TKey2> other
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function HasIntersection(Of T, TKey, TKey2) ( 
	compositeRange As CompositeRange(Of T, TKey),
	other As Range(Of T, TKey2)
) As Boolean
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member HasIntersection : 
        compositeRange : CompositeRange<'T, 'TKey> * 
        other : Range<'T, 'TKey2> -> bool 

```


#### Parameters
&nbsp;<dl><dt>compositeRange</dt><dd>Type: <a href="T_CodeJam_Ranges_CompositeRange_2">CodeJam.Ranges.CompositeRange</a>(*T*, *TKey*)<br />The source range.</dd><dt>other</dt><dd>Type: <a href="T_CodeJam_Ranges_Range_2">CodeJam.Ranges.Range</a>(*T*, *TKey2*)<br />The range to check.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the range values.</dd><dt>TKey</dt><dd>The type of the range key</dd><dt>TKey2</dt><dd>The type of the other range key</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true`, if the composite range has intersection with another range.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange</a>(*T*, *TKey*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions Class</a><br /><a href="Overload_CodeJam_Ranges_CompositeRangeExtensions_HasIntersection">HasIntersection Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />
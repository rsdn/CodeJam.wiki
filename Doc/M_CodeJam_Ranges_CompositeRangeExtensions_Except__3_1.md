# CompositeRangeExtensions.Except(*T*, *TKey*, *TCompositeRange*) Method (CompositeRange(*T*, *TKey*), *TCompositeRange*)
 

Returns source range with other range excluded.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static CompositeRange<T, TKey> Except<T, TKey, TCompositeRange>(
	this CompositeRange<T, TKey> compositeRange,
	TCompositeRange other
)
where TCompositeRange : Object, ICompositeRange<T>

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Except(Of T, TKey, TCompositeRange As {Object, ICompositeRange(Of T)}) ( 
	compositeRange As CompositeRange(Of T, TKey),
	other As TCompositeRange
) As CompositeRange(Of T, TKey)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Except : 
        compositeRange : CompositeRange<'T, 'TKey> * 
        other : 'TCompositeRange -> CompositeRange<'T, 'TKey>  when 'TCompositeRange : Object and ICompositeRange<'T>

```


#### Parameters
&nbsp;<dl><dt>compositeRange</dt><dd>Type: <a href="T_CodeJam_Ranges_CompositeRange_2">CodeJam.Ranges.CompositeRange</a>(*T*, *TKey*)<br />The source range.</dd><dt>other</dt><dd>Type: *TCompositeRange*<br />The range to intersect with.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the range values.</dd><dt>TKey</dt><dd>The type of the range key</dd><dt>TCompositeRange</dt><dd>The type of another range.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange</a>(*T*, *TKey*)<br />Source range with other range excluded.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange</a>(*T*, *TKey*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions Class</a><br /><a href="Overload_CodeJam_Ranges_CompositeRangeExtensions_Except">Except Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />
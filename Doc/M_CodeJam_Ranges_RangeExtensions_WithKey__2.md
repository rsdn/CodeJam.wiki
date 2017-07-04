# RangeExtensions.WithKey(*T*, *TKey2*) Method (Range(*T*), *TKey2*)
 

Creates a new range with the key specified.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static Range<T, TKey2> WithKey<T, TKey2>(
	this Range<T> range,
	TKey2 key
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function WithKey(Of T, TKey2) ( 
	range As Range(Of T),
	key As TKey2
) As Range(Of T, TKey2)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member WithKey : 
        range : Range<'T> * 
        key : 'TKey2 -> Range<'T, 'TKey2> 

```


#### Parameters
&nbsp;<dl><dt>range</dt><dd>Type: <a href="T_CodeJam_Ranges_Range_1">CodeJam.Ranges.Range</a>(*T*)<br />The source range.</dd><dt>key</dt><dd>Type: *TKey2*<br />The value of the new key.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the range values.</dd><dt>TKey2</dt><dd>The type of the new key.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_Range_2">Range</a>(*T*, *TKey2*)<br />A new range with the key specified.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_Ranges_Range_1">Range</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions Class</a><br /><a href="Overload_CodeJam_Ranges_RangeExtensions_WithKey">WithKey Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />
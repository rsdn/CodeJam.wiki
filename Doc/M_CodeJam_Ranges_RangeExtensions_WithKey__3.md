# RangeExtensions.WithKey(*T*, *TKey*, *TKey2*) Method (Range(*T*, *TKey*), *TKey2*)
 

Creates a new range with the key specified.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static Range<T, TKey2> WithKey<T, TKey, TKey2>(
	this Range<T, TKey> range,
	TKey2 key
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function WithKey(Of T, TKey, TKey2) ( 
	range As Range(Of T, TKey),
	key As TKey2
) As Range(Of T, TKey2)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member WithKey : 
        range : Range<'T, 'TKey> * 
        key : 'TKey2 -> Range<'T, 'TKey2> 

```


#### Parameters
&nbsp;<dl><dt>range</dt><dd>Type: <a href="T_CodeJam_Ranges_Range_2">CodeJam.Ranges.Range</a>(*T*, *TKey*)<br />The source range.</dd><dt>key</dt><dd>Type: *TKey2*<br />The value of the new key.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the range values.</dd><dt>TKey</dt><dd>The type of the range key</dd><dt>TKey2</dt><dd>The type of the new key.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_Range_2">Range</a>(*T*, *TKey2*)<br />A new range with the key specified.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_Ranges_Range_2">Range</a>(*T*, *TKey*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions Class</a><br /><a href="Overload_CodeJam_Ranges_RangeExtensions_WithKey">WithKey Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />
# RangeExtensions.WithoutKey(*T*, *TKey*) Method 
 

Creates a range without a range key.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static Range<T> WithoutKey<T, TKey>(
	this Range<T, TKey> range
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function WithoutKey(Of T, TKey) ( 
	range As Range(Of T, TKey)
) As Range(Of T)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member WithoutKey : 
        range : Range<'T, 'TKey> -> Range<'T> 

```


#### Parameters
&nbsp;<dl><dt>range</dt><dd>Type: <a href="T_CodeJam_Ranges_Range_2">CodeJam.Ranges.Range</a>(*T*, *TKey*)<br />The range to remove key from.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the range values.</dd><dt>TKey</dt><dd>The type of the key.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_Range_1">Range</a>(*T*)<br />A new range without a key.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_Ranges_Range_2">Range</a>(*T*, *TKey*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions Class</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />
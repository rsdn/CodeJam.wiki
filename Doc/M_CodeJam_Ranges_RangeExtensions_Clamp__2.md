# RangeExtensions.Clamp(*T*, *TKey*) Method (Range(*T*, *TKey*), *T*)
 

Ensures that the value fits into a range.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static T Clamp<T, TKey>(
	this Range<T, TKey> range,
	T value
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Clamp(Of T, TKey) ( 
	range As Range(Of T, TKey),
	value As T
) As T
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Clamp : 
        range : Range<'T, 'TKey> * 
        value : 'T -> 'T 

```


#### Parameters
&nbsp;<dl><dt>range</dt><dd>Type: <a href="T_CodeJam_Ranges_Range_2">CodeJam.Ranges.Range</a>(*T*, *TKey*)<br />The range the value will be fitted to.</dd><dt>value</dt><dd>Type: *T*<br />The value to be adjusted.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the range values.</dd><dt>TKey</dt><dd>The type of the range key</dd></dl>

#### Return Value
Type: *T*<br />A new value that fits into a range specified

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_Ranges_Range_2">Range</a>(*T*, *TKey*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>The range is empty or any of its boundaries is exclusive.</td></tr></table>

## See Also


#### Reference
<a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions Class</a><br /><a href="Overload_CodeJam_Ranges_RangeExtensions_Clamp">Clamp Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />
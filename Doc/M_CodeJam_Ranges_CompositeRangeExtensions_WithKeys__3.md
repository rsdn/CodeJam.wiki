# CompositeRangeExtensions.WithKeys(*T*, *TKey*, *TKey2*) Method (CompositeRange(*T*, *TKey*), Func(*TKey*, *TKey2*))
 

Creates a new composite range with the key specified.

**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static CompositeRange<T, TKey2> WithKeys<T, TKey, TKey2>(
	this CompositeRange<T, TKey> compositeRange,
	Func<TKey, TKey2> keySelector
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function WithKeys(Of T, TKey, TKey2) ( 
	compositeRange As CompositeRange(Of T, TKey),
	keySelector As Func(Of TKey, TKey2)
) As CompositeRange(Of T, TKey2)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member WithKeys : 
        compositeRange : CompositeRange<'T, 'TKey> * 
        keySelector : Func<'TKey, 'TKey2> -> CompositeRange<'T, 'TKey2> 

```


#### Parameters
&nbsp;<dl><dt>compositeRange</dt><dd>Type: <a href="T_CodeJam_Ranges_CompositeRange_2">CodeJam.Ranges.CompositeRange</a>(*T*, *TKey*)<br />The source range.</dd><dt>keySelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TKey*, *TKey2*)<br />Callback to obtain a value for the range key.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the range values.</dd><dt>TKey</dt><dd>The type of the range key</dd><dt>TKey2</dt><dd>The type of the new key.</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange</a>(*T*, *TKey2*)<br />A new composite range with the key specified.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange</a>(*T*, *TKey*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions Class</a><br /><a href="Overload_CodeJam_Ranges_CompositeRangeExtensions_WithKeys">WithKeys Overload</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />
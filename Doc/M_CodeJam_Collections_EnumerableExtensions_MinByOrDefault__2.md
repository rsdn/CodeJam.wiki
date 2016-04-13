# EnumerableExtensions.MinByOrDefault(*TSource*, *TValue*) Method (IEnumerable(*TSource*), Func(*TSource*, *TValue*), IComparer(*TValue*), *TSource*)
 _**\[This is preliminary documentation and is subject to change.\]**_

Invokes a *selector* on each element of a *source* and returns the item with minimum value.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static TSource MinByOrDefault<TSource, TValue>(
	this IEnumerable<TSource> source,
	Func<TSource, TValue> selector,
	IComparer<TValue> comparer,
	TSource defaultValue = null
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function MinByOrDefault(Of TSource, TValue) ( 
	source As IEnumerable(Of TSource),
	selector As Func(Of TSource, TValue),
	comparer As IComparer(Of TValue),
	Optional defaultValue As TSource = Nothing
) As TSource
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member MinByOrDefault : 
        source : IEnumerable<'TSource> * 
        selector : Func<'TSource, 'TValue> * 
        comparer : IComparer<'TValue> * 
        ?defaultValue : 'TSource 
(* Defaults:
        let _defaultValue = defaultArg defaultValue null
*)
-> 'TSource 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*TSource*)<br />A sequence of values to determine the minimum value of.</dd><dt>selector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TSource*, *TValue*)<br />A transform function to apply to each element.</dd><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">System.Collections.Generic.IComparer</a>(*TValue*)<br />The <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer(T)</a> to compare values.</dd><dt>defaultValue (Optional)</dt><dd>Type: *TSource*<br />Value returned if collection contains no not null elements.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>The type of the elements of source.</dd><dt>TValue</dt><dd>Type of the value</dd></dl>

#### Return Value
Type: *TSource*<br />The item with minimum value in the sequence or *TSource* default value if *source* has no not null elements.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TSource*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions Class</a><br /><a href="Overload_CodeJam_Collections_EnumerableExtensions_MinByOrDefault">MinByOrDefault Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />
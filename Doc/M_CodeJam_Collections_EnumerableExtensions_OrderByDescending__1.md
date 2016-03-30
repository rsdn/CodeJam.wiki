# EnumerableExtensions.OrderByDescending(*TSource*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Sorts the elements of a sequence in descending order.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[NotNullAttribute]
[PureAttribute]
public static IOrderedEnumerable<TSource> OrderByDescending<TSource>(
	[NotNullAttribute] this IEnumerable<TSource> source
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
<NotNullAttribute>
<PureAttribute>
Public Shared Function OrderByDescending(Of TSource) ( 
	<NotNullAttribute> source As IEnumerable(Of TSource)
) As IOrderedEnumerable(Of TSource)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<NotNullAttribute>]
[<PureAttribute>]
static member OrderByDescending : 
        [<NotNullAttribute>] source : IEnumerable<'TSource> -> IOrderedEnumerable<'TSource> 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*TSource*)<br />A sequence of values to order.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>The type of the elements of source.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534852" target="_blank">IOrderedEnumerable</a>(*TSource*)<br />An <a href="http://msdn2.microsoft.com/en-us/library/bb534852" target="_blank">IOrderedEnumerable(TElement)</a> whose elements are sorted.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TSource*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions Class</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />
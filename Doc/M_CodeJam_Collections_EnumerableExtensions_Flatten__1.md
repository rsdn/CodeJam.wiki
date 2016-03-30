# EnumerableExtensions.Flatten(*T*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns a flattened sequence from a graph or hierarchy of elements by using the specified children selector.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[NotNullAttribute]
[PureAttribute]
public static IEnumerable<T> Flatten<T>(
	[NotNullAttribute] this IEnumerable<T> source,
	[NotNullAttribute] Func<T, IEnumerable<T>> childrenSelector
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
<NotNullAttribute>
<PureAttribute>
Public Shared Function Flatten(Of T) ( 
	<NotNullAttribute> source As IEnumerable(Of T),
	<NotNullAttribute> childrenSelector As Func(Of T, IEnumerable(Of T))
) As IEnumerable(Of T)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<NotNullAttribute>]
[<PureAttribute>]
static member Flatten : 
        [<NotNullAttribute>] source : IEnumerable<'T> * 
        [<NotNullAttribute>] childrenSelector : Func<'T, IEnumerable<'T>> -> IEnumerable<'T> 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*T*)<br />The source hierarchy to flatten.</dd><dt>childrenSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*T*, <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*T*))<br />A function used to retrieve the children of an element.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*T*)<br />A flat sequence of elements produced from the elements in the source hierarchy.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions Class</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />
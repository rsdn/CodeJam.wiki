# EnumerableExtensions.Prepend(*T*) Method (IEnumerable(*T*), *T*[])
 _**\[This is preliminary documentation and is subject to change.\]**_

Prepends specified *elements* to the collection start.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PureAttribute]
[NotNullAttribute]
public static IEnumerable<T> Prepend<T>(
	[NotNullAttribute] this IEnumerable<T> source,
	params T[] elements
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
<PureAttribute>
<NotNullAttribute>
Public Shared Function Prepend(Of T) ( 
	<NotNullAttribute> source As IEnumerable(Of T),
	ParamArray elements As T()
) As IEnumerable(Of T)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<PureAttribute>]
[<NotNullAttribute>]
static member Prepend : 
        [<NotNullAttribute>] source : IEnumerable<'T> * 
        elements : 'T[] -> IEnumerable<'T> 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*T*)<br />\[Missing <param name="source"/> documentation for "M:CodeJam.Collections.EnumerableExtensions.Prepend``1(System.Collections.Generic.IEnumerable{``0},``0[])"\]</dd><dt>elements</dt><dd>Type: *T*[]<br />\[Missing <param name="elements"/> documentation for "M:CodeJam.Collections.EnumerableExtensions.Prepend``1(System.Collections.Generic.IEnumerable{``0},``0[])"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*T*)<br />\[Missing <returns> documentation for "M:CodeJam.Collections.EnumerableExtensions.Prepend``1(System.Collections.Generic.IEnumerable{``0},``0[])"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions Class</a><br /><a href="Overload_CodeJam_Collections_EnumerableExtensions_Prepend">Prepend Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />
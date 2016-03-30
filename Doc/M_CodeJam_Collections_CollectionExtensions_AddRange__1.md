# CollectionExtensions.AddRange(*T*) Method (ICollection(*T*), IEnumerable(*T*))
 _**\[This is preliminary documentation and is subject to change.\]**_

Adds the elements to the end of the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a>.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static void AddRange<T>(
	[NotNullAttribute] this ICollection<T> source,
	[NotNullAttribute] IEnumerable<T> items
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub AddRange(Of T) ( 
	<NotNullAttribute> source As ICollection(Of T),
	<NotNullAttribute> items As IEnumerable(Of T)
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member AddRange : 
        [<NotNullAttribute>] source : ICollection<'T> * 
        [<NotNullAttribute>] items : IEnumerable<'T> -> unit 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">System.Collections.Generic.ICollection</a>(*T*)<br />The collection to add the elements to.</dd><dt>items</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*T*)<br />The items to add to the collection.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the items that the collection contains.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_CollectionExtensions">CollectionExtensions Class</a><br /><a href="Overload_CodeJam_Collections_CollectionExtensions_AddRange">AddRange Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />
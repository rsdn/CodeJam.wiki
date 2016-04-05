# QueryableExtensions.Page(*T*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Extracts *pageSize* elements from a sequence at a particular one-based page number.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static IQueryable<T> Page<T>(
	this IQueryable<T> source,
	int pageIndex,
	int pageSize
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Page(Of T) ( 
	source As IQueryable(Of T),
	pageIndex As Integer,
	pageSize As Integer
) As IQueryable(Of T)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Page : 
        source : IQueryable<'T> * 
        pageIndex : int * 
        pageSize : int -> IQueryable<'T> 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb351562" target="_blank">System.Linq.IQueryable</a>(*T*)<br />The sequence from which to page.</dd><dt>pageIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The one-based page number.</dd><dt>pageSize</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The size of the page.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the elements in the source sequence.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb351562" target="_blank">IQueryable</a>(*T*)<br />A new sequence containing elements are at the specified *pageIndex* from the source sequence.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/bb351562" target="_blank">IQueryable</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_QueryableExtensions">QueryableExtensions Class</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />
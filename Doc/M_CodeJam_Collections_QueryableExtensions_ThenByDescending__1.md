# QueryableExtensions.ThenByDescending(*T*) Method 
 

Performs a subsequent ordering of the elements in a sequence in descending order according to a key.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static IOrderedQueryable<T> ThenByDescending<T>(
	this IOrderedQueryable<T> source,
	string property
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function ThenByDescending(Of T) ( 
	source As IOrderedQueryable(Of T),
	property As String
) As IOrderedQueryable(Of T)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member ThenByDescending : 
        source : IOrderedQueryable<'T> * 
        property : string -> IOrderedQueryable<'T> 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb340178" target="_blank">System.Linq.IOrderedQueryable</a>(*T*)<br />An <a href="http://msdn2.microsoft.com/en-us/library/bb534852" target="_blank">IOrderedEnumerable(TElement)</a> that contains elements to sort.</dd><dt>property</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The property name.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:CodeJam.Collections.QueryableExtensions.ThenByDescending``1(System.Linq.IOrderedQueryable{``0},System.String)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb340178" target="_blank">IOrderedQueryable</a>(*T*)<br />An <a href="http://msdn2.microsoft.com/en-us/library/bb340178" target="_blank">IOrderedQueryable(T)</a> whose elements are sorted according to a key.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/bb340178" target="_blank">IOrderedQueryable</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_QueryableExtensions">QueryableExtensions Class</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />
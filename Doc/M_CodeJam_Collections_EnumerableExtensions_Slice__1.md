# EnumerableExtensions.Slice(*T*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Extracts *count* elements from a sequence at a particular zero-based starting index.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static IEnumerable<T> Slice<T>(
	this IEnumerable<T> source,
	int startIndex,
	int count
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Slice(Of T) ( 
	source As IEnumerable(Of T),
	startIndex As Integer,
	count As Integer
) As IEnumerable(Of T)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Slice : 
        source : IEnumerable<'T> * 
        startIndex : int * 
        count : int -> IEnumerable<'T> 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*T*)<br />The sequence from which to extract elements.</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based index at which to begin slicing.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of items to slice out of the index.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the elements in the source sequence.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*T*)<br />A new sequence containing any elements sliced out from the source sequence.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
If the starting position or count specified result in slice extending past the end of the sequence, it will return all elements up to that point. There is no guarantee that the resulting sequence will contain the number of elements requested - it may have anywhere from 0 to *count*.<br /> This method is implemented in an optimized manner for any sequence implementing `IList{T}`.<br /> The result of Slice() is identical to: `sequence.Skip(startIndex).Take(count)`.

## See Also


#### Reference
<a href="T_CodeJam_Collections_EnumerableExtensions">EnumerableExtensions Class</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />
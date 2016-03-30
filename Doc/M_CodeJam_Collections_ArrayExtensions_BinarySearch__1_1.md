# ArrayExtensions.BinarySearch(*T*) Method (*T*[], Int32, Int32, *T*, IComparer(*T*))
 _**\[This is preliminary documentation and is subject to change.\]**_

Searches a range of elements in a one-dimensional sorted <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> for a value, using the specified <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer(T)</a> generic interface.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PureAttribute]
public static int BinarySearch<T>(
	[NotNullAttribute] this T[] array,
	int index,
	int length,
	T value,
	IComparer<T> comparer
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
<PureAttribute>
Public Shared Function BinarySearch(Of T) ( 
	<NotNullAttribute> array As T(),
	index As Integer,
	length As Integer,
	value As T,
	comparer As IComparer(Of T)
) As Integer
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<PureAttribute>]
static member BinarySearch : 
        [<NotNullAttribute>] array : 'T[] * 
        index : int * 
        length : int * 
        value : 'T * 
        comparer : IComparer<'T> -> int 

```


#### Parameters
&nbsp;<dl><dt>array</dt><dd>Type: *T*[]<br />The sorted one-dimensional, zero-based <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> to search.</dd><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The starting index of the range to search.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The length of the range to search.</dd><dt>value</dt><dd>Type: *T*<br />The object to search for.</dd><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">System.Collections.Generic.IComparer</a>(*T*)<br />The <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer(T)</a> implementation to use when comparing elements.-or- null to use the <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable(T)</a> implementation of each element.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the elements of the array.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The index of the specified *value* in the specified *array*, if *value* is found. If *value* is not found and *value* is less than one or more elements in *array*, a negative number which is the bitwise complement of the index of the first element that is larger than *value*. If *value* is not found and *value* is greater than any of the elements in *array*, a negative number which is the bitwise complement of (the index of the last element plus 1).

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*array* is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*index* is less than the lower bound of *array*.-or-*length* is less than zero.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*index* and *length* do not specify a valid range in *array*.-or-*comparer* is null, and *value* is of a type that is not compatible with the elements of *array*.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>*comparer* is null, *value* does not implement the <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable(T)</a> generic interface, and the search encounters an element that does not implement the <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable(T)</a> generic interface.</td></tr></table>

## See Also


#### Reference
<a href="T_CodeJam_Collections_ArrayExtensions">ArrayExtensions Class</a><br /><a href="Overload_CodeJam_Collections_ArrayExtensions_BinarySearch">BinarySearch Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />
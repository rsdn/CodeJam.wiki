# ArrayExtensions.IndexOf(*T*) Method (*T*[], *T*, Int32, Int32)
 _**\[This is preliminary documentation and is subject to change.\]**_

Searches for the specified object and returns the index of the first occurrence within the range of elements in the <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> that starts at the specified index and contains the specified number of elements.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PureAttribute]
public static int IndexOf<T>(
	[NotNullAttribute] this T[] array,
	T value,
	int startIndex,
	int count
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
<PureAttribute>
Public Shared Function IndexOf(Of T) ( 
	<NotNullAttribute> array As T(),
	value As T,
	startIndex As Integer,
	count As Integer
) As Integer
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<PureAttribute>]
static member IndexOf : 
        [<NotNullAttribute>] array : 'T[] * 
        value : 'T * 
        startIndex : int * 
        count : int -> int 

```


#### Parameters
&nbsp;<dl><dt>array</dt><dd>Type: *T*[]<br />The one-dimensional, zero-based <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> to search.</dd><dt>value</dt><dd>Type: *T*<br />The object to locate in *array*.</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based starting index of the search. 0 (zero) is valid in an empty array.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of elements in the section to search.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the elements of the array.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The zero-based index of the first occurrence of *value* within the range of elements in *array* that starts at *startIndex* and contains the number of elements specified in *count*, if found; otherwise, –1.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*array* is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*startIndex* is outside the range of valid indexes for *array*.-or-*count* is less than zero.-or-*startIndex* and *count* do not specify a valid section in *array*.</td></tr></table>

## See Also


#### Reference
<a href="T_CodeJam_Collections_ArrayExtensions">ArrayExtensions Class</a><br /><a href="Overload_CodeJam_Collections_ArrayExtensions_IndexOf">IndexOf Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />
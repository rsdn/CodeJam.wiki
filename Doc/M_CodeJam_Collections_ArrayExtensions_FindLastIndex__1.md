# ArrayExtensions.FindLastIndex(*T*) Method (*T*[], Int32, Int32, Predicate(*T*))
 _**\[This is preliminary documentation and is subject to change.\]**_

Searches for an element that matches the conditions defined by the specified predicate, and returns the zero-based index of the last occurrence within the range of elements in the <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> that contains the specified number of elements and ends at the specified index.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PureAttribute]
public static int FindLastIndex<T>(
	[NotNullAttribute] this T[] array,
	int startIndex,
	int count,
	[NotNullAttribute][InstantHandleAttribute] Predicate<T> match
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
<PureAttribute>
Public Shared Function FindLastIndex(Of T) ( 
	<NotNullAttribute> array As T(),
	startIndex As Integer,
	count As Integer,
	<NotNullAttribute><InstantHandleAttribute> match As Predicate(Of T)
) As Integer
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<PureAttribute>]
static member FindLastIndex : 
        [<NotNullAttribute>] array : 'T[] * 
        startIndex : int * 
        count : int * 
        [<NotNullAttribute>][<InstantHandleAttribute>] match : Predicate<'T> -> int 

```


#### Parameters
&nbsp;<dl><dt>array</dt><dd>Type: *T*[]<br />The one-dimensional, zero-based <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> to search.</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based starting index of the backward search.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of elements in the section to search.</dd><dt>match</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">System.Predicate</a>(*T*)<br />The <a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">Predicate(T)</a> that defines the conditions of the element to search for.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the elements of the array.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The zero-based index of the last occurrence of an element that matches the conditions defined by *match*, if found; otherwise, –1.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*array* is null.-or-*match* is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*startIndex* is outside the range of valid indexes for *array*.-or-*count* is less than zero.-or-*startIndex* and *count* do not specify a valid section in *array*.</td></tr></table>

## See Also


#### Reference
<a href="T_CodeJam_Collections_ArrayExtensions">ArrayExtensions Class</a><br /><a href="Overload_CodeJam_Collections_ArrayExtensions_FindLastIndex">FindLastIndex Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />
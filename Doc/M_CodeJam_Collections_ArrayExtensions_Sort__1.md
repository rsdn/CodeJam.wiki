# ArrayExtensions.Sort(*T*) Method (*T*[])
 _**\[This is preliminary documentation and is subject to change.\]**_

Sorts the elements in an entire <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> using the <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable(T)</a> generic interface implementation of each element of the <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a>.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static void Sort<T>(
	[NotNullAttribute] this T[] array
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub Sort(Of T) ( 
	<NotNullAttribute> array As T()
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Sort : 
        [<NotNullAttribute>] array : 'T[] -> unit 

```


#### Parameters
&nbsp;<dl><dt>array</dt><dd>Type: *T*[]<br />The one-dimensional, zero-based <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> to sort.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the elements of the array.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*array* is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>One or more elements in *array* do not implement the <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable(T)</a> generic interface.</td></tr></table>

## See Also


#### Reference
<a href="T_CodeJam_Collections_ArrayExtensions">ArrayExtensions Class</a><br /><a href="Overload_CodeJam_Collections_ArrayExtensions_Sort">Sort Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />
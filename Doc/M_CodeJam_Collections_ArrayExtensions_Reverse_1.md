# ArrayExtensions.Reverse Method (Array, Int32, Int32)
 _**\[This is preliminary documentation and is subject to change.\]**_

Reverses the sequence of the elements in a range of elements in the one-dimensional <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a>.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static void Reverse(
	[NotNullAttribute] this Array array,
	int index,
	int length
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub Reverse ( 
	<NotNullAttribute> array As Array,
	index As Integer,
	length As Integer
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Reverse : 
        [<NotNullAttribute>] array : Array * 
        index : int * 
        length : int -> unit 

```


#### Parameters
&nbsp;<dl><dt>array</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">System.Array</a><br />The one-dimensional <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> to reverse.</dd><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The starting index of the section to reverse.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of elements in the section to reverse.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*array* is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/dk917s00" target="_blank">RankException</a></td><td>*array* is multidimensional.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*index* is less than the lower bound of *array*.-or-*length* is less than zero.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*index* and *length* do not specify a valid range in *array*.</td></tr></table>

## See Also


#### Reference
<a href="T_CodeJam_Collections_ArrayExtensions">ArrayExtensions Class</a><br /><a href="Overload_CodeJam_Collections_ArrayExtensions_Reverse">Reverse Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />
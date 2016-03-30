# ArrayExtensions.Copy Method (Array, Array, Int64)
 _**\[This is preliminary documentation and is subject to change.\]**_

Copies a range of elements from an <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> starting at the first element and pastes them into another <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> starting at the first element. The length is specified as a 64-bit integer.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static void Copy(
	[NotNullAttribute] this Array sourceArray,
	[NotNullAttribute] Array destinationArray,
	long length
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub Copy ( 
	<NotNullAttribute> sourceArray As Array,
	<NotNullAttribute> destinationArray As Array,
	length As Long
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Copy : 
        [<NotNullAttribute>] sourceArray : Array * 
        [<NotNullAttribute>] destinationArray : Array * 
        length : int64 -> unit 

```


#### Parameters
&nbsp;<dl><dt>sourceArray</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">System.Array</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> that contains the data to copy.</dd><dt>destinationArray</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">System.Array</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> that receives the data.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />A 64-bit integer that represents the number of elements to copy. The integer must be between zero and <a href="http://msdn2.microsoft.com/en-us/library/92chhbf3" target="_blank">MaxValue</a>, inclusive.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*sourceArray* is null.-or-*destinationArray* is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/dk917s00" target="_blank">RankException</a></td><td>*sourceArray* and *destinationArray* have different ranks.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/1y8yfdw4" target="_blank">ArrayTypeMismatchException</a></td><td>*sourceArray* and *destinationArray* are of incompatible types.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/03tbzscz" target="_blank">InvalidCastException</a></td><td>At least one element in *sourceArray* cannot be cast to the type of *destinationArray*.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*length* is less than 0 or greater than <a href="http://msdn2.microsoft.com/en-us/library/92chhbf3" target="_blank">MaxValue</a>.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*length* is greater than the number of elements in *sourceArray*.-or-*length* is greater than the number of elements in *destinationArray*.</td></tr></table>

## See Also


#### Reference
<a href="T_CodeJam_Collections_ArrayExtensions">ArrayExtensions Class</a><br /><a href="Overload_CodeJam_Collections_ArrayExtensions_Copy">Copy Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />
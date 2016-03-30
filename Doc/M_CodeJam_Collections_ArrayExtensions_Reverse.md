# ArrayExtensions.Reverse Method (Array)
 _**\[This is preliminary documentation and is subject to change.\]**_

Reverses the sequence of the elements in the entire one-dimensional <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a>.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static void Reverse(
	[NotNullAttribute] this Array array
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub Reverse ( 
	<NotNullAttribute> array As Array
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Reverse : 
        [<NotNullAttribute>] array : Array -> unit 

```


#### Parameters
&nbsp;<dl><dt>array</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">System.Array</a><br />The one-dimensional <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> to reverse.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*array* is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/dk917s00" target="_blank">RankException</a></td><td>*array* is multidimensional.</td></tr></table>

## See Also


#### Reference
<a href="T_CodeJam_Collections_ArrayExtensions">ArrayExtensions Class</a><br /><a href="Overload_CodeJam_Collections_ArrayExtensions_Reverse">Reverse Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />
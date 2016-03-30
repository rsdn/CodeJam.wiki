# ArrayExtensions.AsReadOnly(*T*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns a read-only wrapper for the specified array.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[NotNullAttribute]
[PureAttribute]
public static ReadOnlyCollection<T> AsReadOnly<T>(
	[NotNullAttribute] this T[] array
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
<NotNullAttribute>
<PureAttribute>
Public Shared Function AsReadOnly(Of T) ( 
	<NotNullAttribute> array As T()
) As ReadOnlyCollection(Of T)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<NotNullAttribute>]
[<PureAttribute>]
static member AsReadOnly : 
        [<NotNullAttribute>] array : 'T[] -> ReadOnlyCollection<'T> 

```


#### Parameters
&nbsp;<dl><dt>array</dt><dd>Type: *T*[]<br />The one-dimensional, zero-based array to wrap in a read-only <a href="http://msdn2.microsoft.com/en-us/library/ms132474" target="_blank">ReadOnlyCollection(T)</a> wrapper.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the elements of the array.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132474" target="_blank">ReadOnlyCollection</a>(*T*)<br />A read-only <a href="http://msdn2.microsoft.com/en-us/library/ms132474" target="_blank">ReadOnlyCollection(T)</a> wrapper for the specified array.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*array* is null.</td></tr></table>

## See Also


#### Reference
<a href="T_CodeJam_Collections_ArrayExtensions">ArrayExtensions Class</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />
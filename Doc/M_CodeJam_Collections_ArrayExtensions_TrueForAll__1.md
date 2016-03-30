# ArrayExtensions.TrueForAll(*T*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Determines whether every element in the array matches the conditions defined by the specified predicate.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PureAttribute]
public static bool TrueForAll<T>(
	[NotNullAttribute] this T[] array,
	[NotNullAttribute][InstantHandleAttribute] Predicate<T> match
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
<PureAttribute>
Public Shared Function TrueForAll(Of T) ( 
	<NotNullAttribute> array As T(),
	<NotNullAttribute><InstantHandleAttribute> match As Predicate(Of T)
) As Boolean
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<PureAttribute>]
static member TrueForAll : 
        [<NotNullAttribute>] array : 'T[] * 
        [<NotNullAttribute>][<InstantHandleAttribute>] match : Predicate<'T> -> bool 

```


#### Parameters
&nbsp;<dl><dt>array</dt><dd>Type: *T*[]<br />The one-dimensional, zero-based <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> to check against the conditions</dd><dt>match</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">System.Predicate</a>(*T*)<br />The <a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">Predicate(T)</a> that defines the conditions to check against the elements.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the elements of the array.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if every element in *array* matches the conditions defined by the specified predicate; otherwise, false. If there are no elements in the array, the return value is true.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*array* is null.-or-*match* is null.</td></tr></table>

## See Also


#### Reference
<a href="T_CodeJam_Collections_ArrayExtensions">ArrayExtensions Class</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />
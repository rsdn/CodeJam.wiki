# ArrayExtensions.FindAll(*T*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Retrieves all the elements that match the conditions defined by the specified predicate.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[NotNullAttribute]
[PureAttribute]
public static T[] FindAll<T>(
	[NotNullAttribute] this T[] array,
	[NotNullAttribute][InstantHandleAttribute] Predicate<T> match
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
<NotNullAttribute>
<PureAttribute>
Public Shared Function FindAll(Of T) ( 
	<NotNullAttribute> array As T(),
	<NotNullAttribute><InstantHandleAttribute> match As Predicate(Of T)
) As T()
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<NotNullAttribute>]
[<PureAttribute>]
static member FindAll : 
        [<NotNullAttribute>] array : 'T[] * 
        [<NotNullAttribute>][<InstantHandleAttribute>] match : Predicate<'T> -> 'T[] 

```


#### Parameters
&nbsp;<dl><dt>array</dt><dd>Type: *T*[]<br />The one-dimensional, zero-based <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> to search.</dd><dt>match</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">System.Predicate</a>(*T*)<br />The <a href="http://msdn2.microsoft.com/en-us/library/bfcke1bz" target="_blank">Predicate(T)</a> that defines the conditions of the elements to search for.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the elements of the array.</dd></dl>

#### Return Value
Type: *T*[]<br />An <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> containing all the elements that match the conditions defined by the specified predicate, if found; otherwise, an empty <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a>.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*array* is null.-or-*match* is null.</td></tr></table>

## See Also


#### Reference
<a href="T_CodeJam_Collections_ArrayExtensions">ArrayExtensions Class</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />
# ArrayExtensions.EqualsTo(*T*) Method (*T*[], *T*[], IEqualityComparer(*T*))
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns true, if length and content of *a* equals *b*.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static bool EqualsTo<T>(
	this T[] a,
	T[] b,
	IEqualityComparer<T> comparer
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function EqualsTo(Of T) ( 
	a As T(),
	b As T(),
	comparer As IEqualityComparer(Of T)
) As Boolean
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member EqualsTo : 
        a : 'T[] * 
        b : 'T[] * 
        comparer : IEqualityComparer<'T> -> bool 

```


#### Parameters
&nbsp;<dl><dt>a</dt><dd>Type: *T*[]<br />The first array to compare.</dd><dt>b</dt><dd>Type: *T*[]<br />The second array to compare.</dd><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">System.Collections.Generic.IEqualityComparer</a>(*T*)<br />Instance of <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer(T)</a> to compare values.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of array item.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if content of *a* equals to *b*, `false` otherwise.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*comparer* is null.</td></tr></table>

## See Also


#### Reference
<a href="T_CodeJam_Collections_ArrayExtensions">ArrayExtensions Class</a><br /><a href="Overload_CodeJam_Collections_ArrayExtensions_EqualsTo">EqualsTo Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />
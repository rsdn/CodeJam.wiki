# ArrayExtensions.EqualsTo(*T*) Method (Nullable(*T*)[], Nullable(*T*)[])
 

Returns true, if length and content of *a* equals *b*.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static bool EqualsTo<T>(
	this Nullable<T>[] a,
	Nullable<T>[] b
)
where T : struct, new(), IEquatable<T>

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function EqualsTo(Of T As {Structure, New, IEquatable(Of T)}) ( 
	a As Nullable(Of T)(),
	b As Nullable(Of T)()
) As Boolean
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member EqualsTo : 
        a : Nullable<'T>[] * 
        b : Nullable<'T>[] -> bool  when 'T : struct, new() and IEquatable<'T>

```


#### Parameters
&nbsp;<dl><dt>a</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">System.Nullable</a>(*T*)[]<br />The first array to compare.</dd><dt>b</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">System.Nullable</a>(*T*)[]<br />The second array to compare.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of array item.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if content of *a* equals to *b*, `false` otherwise.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_ArrayExtensions">ArrayExtensions Class</a><br /><a href="Overload_CodeJam_Collections_ArrayExtensions_EqualsTo">EqualsTo Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />
# ArrayExtensions.EqualsTo Method (Nullable(TimeSpan)[], Nullable(TimeSpan)[])
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns true, if length and content of *a* equals *b*.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PureAttribute]
public static bool EqualsTo(
	[CanBeNullAttribute] this Nullable<TimeSpan>[] a,
	[CanBeNullAttribute] Nullable<TimeSpan>[] b
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
<PureAttribute>
Public Shared Function EqualsTo ( 
	<CanBeNullAttribute> a As Nullable(Of TimeSpan)(),
	<CanBeNullAttribute> b As Nullable(Of TimeSpan)()
) As Boolean
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<PureAttribute>]
static member EqualsTo : 
        [<CanBeNullAttribute>] a : Nullable<TimeSpan>[] * 
        [<CanBeNullAttribute>] b : Nullable<TimeSpan>[] -> bool 

```


#### Parameters
&nbsp;<dl><dt>a</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">System.Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a>)[]<br />The first array to compare.</dd><dt>b</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">System.Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/269ew577" target="_blank">TimeSpan</a>)[]<br />The second array to compare.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:CodeJam.Collections.ArrayExtensions.EqualsTo(System.Nullable{System.TimeSpan}[],System.Nullable{System.TimeSpan}[])"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_ArrayExtensions">ArrayExtensions Class</a><br /><a href="Overload_CodeJam_Collections_ArrayExtensions_EqualsTo">EqualsTo Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />
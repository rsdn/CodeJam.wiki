# ArrayExtensions.EqualsTo Method (String[], String[], StringComparison)
 

Returns true, if length and content of *a* equals *b*. A parameter specifies the culture, case, and sort rules used in the comparison.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static bool EqualsTo(
	this string[] a,
	string[] b,
	StringComparison comparison
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function EqualsTo ( 
	a As String(),
	b As String(),
	comparison As StringComparison
) As Boolean
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member EqualsTo : 
        a : string[] * 
        b : string[] * 
        comparison : StringComparison -> bool 

```


#### Parameters
&nbsp;<dl><dt>a</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a>[]<br />The first array to compare.</dd><dt>b</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a>[]<br />The second array to compare.</dd><dt>comparison</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8d9k4871" target="_blank">System.StringComparison</a><br />One of the enumeration values that specifies the rules for the comparison.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true, if length and content of *a* equals *b*.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Collections_ArrayExtensions">ArrayExtensions Class</a><br /><a href="Overload_CodeJam_Collections_ArrayExtensions_EqualsTo">EqualsTo Overload</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />
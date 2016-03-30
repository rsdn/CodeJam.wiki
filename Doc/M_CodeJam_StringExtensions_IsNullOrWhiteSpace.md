# StringExtensions.IsNullOrWhiteSpace Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Infix form of <a href="http://msdn2.microsoft.com/en-us/library/dd992422" target="_blank">IsNullOrWhiteSpace(String)</a>.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PureAttribute]
[ContractAnnotationAttribute("str:null => true")]
public static bool IsNullOrWhiteSpace(
	[CanBeNullAttribute] this string str
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
<PureAttribute>
<ContractAnnotationAttribute("str:null => true")>
Public Shared Function IsNullOrWhiteSpace ( 
	<CanBeNullAttribute> str As String
) As Boolean
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<PureAttribute>]
[<ContractAnnotationAttribute("str:null => true")>]
static member IsNullOrWhiteSpace : 
        [<CanBeNullAttribute>] str : string -> bool 

```


#### Parameters
&nbsp;<dl><dt>str</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="str"/> documentation for "M:CodeJam.StringExtensions.IsNullOrWhiteSpace(System.String)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:CodeJam.StringExtensions.IsNullOrWhiteSpace(System.String)"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_StringExtensions">StringExtensions Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
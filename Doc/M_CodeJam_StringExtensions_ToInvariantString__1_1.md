# StringExtensions.ToInvariantString(*T*) Method (*T*, String)
 _**\[This is preliminary documentation and is subject to change.\]**_

Culture invariant version of <a href="http://msdn2.microsoft.com/en-us/library/bhf180ey" target="_blank">ToString(String, IFormatProvider)</a>

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[NotNullAttribute]
[PureAttribute]
public static string ToInvariantString<T>(
	[NotNullAttribute] this T s,
	string format
)
where T : IFormattable

```

**VB**<br />
``` VB
<ExtensionAttribute>
<NotNullAttribute>
<PureAttribute>
Public Shared Function ToInvariantString(Of T As IFormattable) ( 
	<NotNullAttribute> s As T,
	format As String
) As String
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<NotNullAttribute>]
[<PureAttribute>]
static member ToInvariantString : 
        [<NotNullAttribute>] s : 'T * 
        format : string -> string  when 'T : IFormattable

```


#### Parameters
&nbsp;<dl><dt>s</dt><dd>Type: *T*<br />\[Missing <param name="s"/> documentation for "M:CodeJam.StringExtensions.ToInvariantString``1(``0,System.String)"\]</dd><dt>format</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="format"/> documentation for "M:CodeJam.StringExtensions.ToInvariantString``1(``0,System.String)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />\[Missing <returns> documentation for "M:CodeJam.StringExtensions.ToInvariantString``1(``0,System.String)"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_StringExtensions">StringExtensions Class</a><br /><a href="Overload_CodeJam_StringExtensions_ToInvariantString">ToInvariantString Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
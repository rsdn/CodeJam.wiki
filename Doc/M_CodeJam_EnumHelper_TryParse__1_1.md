# EnumHelper.TryParse(*TEnum*) Method (String, Boolean, *TEnum*)
 _**\[This is preliminary documentation and is subject to change.\]**_

Try to parse the enum value.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static bool TryParse<TEnum>(
	string name,
	bool ignoreCase,
	out TEnum result
)
where TEnum : struct, new(), IComparable, IFormattable, IConvertible

```

**VB**<br />
``` VB
Public Shared Function TryParse(Of TEnum As {Structure, New, IComparable, IFormattable, IConvertible}) ( 
	name As String,
	ignoreCase As Boolean,
	<OutAttribute> ByRef result As TEnum
) As Boolean
```

**F#**<br />
``` F#
static member TryParse : 
        name : string * 
        ignoreCase : bool * 
        result : 'TEnum byref -> bool  when 'TEnum : struct, new() and IComparable and IFormattable and IConvertible

```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name.</dd><dt>ignoreCase</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If set to `true` the case of the name will be ignored.</dd><dt>result</dt><dd>Type: *TEnum*<br />The parsed value.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TEnum</dt><dd>The type of the enum.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true`, if parsing was successful; `false` otherwise.

## See Also


#### Reference
<a href="T_CodeJam_EnumHelper">EnumHelper Class</a><br /><a href="Overload_CodeJam_EnumHelper_TryParse">TryParse Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
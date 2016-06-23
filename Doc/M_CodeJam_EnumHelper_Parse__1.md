# EnumHelper.Parse(*TEnum*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Parse the enum value.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static TEnum Parse<TEnum>(
	string name,
	bool ignoreCase = false
)
where TEnum : struct, new(), IComparable, IFormattable, IConvertible

```

**VB**<br />
``` VB
Public Shared Function Parse(Of TEnum As {Structure, New, IComparable, IFormattable, IConvertible}) ( 
	name As String,
	Optional ignoreCase As Boolean = false
) As TEnum
```

**F#**<br />
``` F#
static member Parse : 
        name : string * 
        ?ignoreCase : bool 
(* Defaults:
        let _ignoreCase = defaultArg ignoreCase false
*)
-> 'TEnum  when 'TEnum : struct, new() and IComparable and IFormattable and IConvertible

```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name.</dd><dt>ignoreCase (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If set to `true` the case of the name will be ignored.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TEnum</dt><dd>The type of the enum.</dd></dl>

#### Return Value
Type: *TEnum*<br />Parsed value.

## See Also


#### Reference
<a href="T_CodeJam_EnumHelper">EnumHelper Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
# EnumHelper.SetFlag(*TEnum*) Method (*TEnum*, *TEnum*, Boolean)
 

Sets or clears the flag depending on *enabled* value.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static TEnum SetFlag<TEnum>(
	this TEnum value,
	TEnum flag,
	bool enabled
)
where TEnum : struct, new(), IComparable, IFormattable, IConvertible

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function SetFlag(Of TEnum As {Structure, New, IComparable, IFormattable, IConvertible}) ( 
	value As TEnum,
	flag As TEnum,
	enabled As Boolean
) As TEnum
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member SetFlag : 
        value : 'TEnum * 
        flag : 'TEnum * 
        enabled : bool -> 'TEnum  when 'TEnum : struct, new() and IComparable and IFormattable and IConvertible

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: *TEnum*<br />The value.</dd><dt>flag</dt><dd>Type: *TEnum*<br />The flag.</dd><dt>enabled</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines whether the flag should be set or cleared.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TEnum</dt><dd>The type of the enum.</dd></dl>

#### Return Value
Type: *TEnum*<br />Bitwise combination of the flag and the value if the *enabled* is `true`; otherwise, the result is the bits of the value excluding the ones from the flag.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_EnumHelper">EnumHelper Class</a><br /><a href="Overload_CodeJam_EnumHelper_SetFlag">SetFlag Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
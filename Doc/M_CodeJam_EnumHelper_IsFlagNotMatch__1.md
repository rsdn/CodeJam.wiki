# EnumHelper.IsFlagNotMatch(*TEnum*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Determines whether any bit from specified flag is not set.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static bool IsFlagNotMatch<TEnum>(
	this TEnum value,
	TEnum flags
)
where TEnum : struct, new(), IComparable, IFormattable, IConvertible

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function IsFlagNotMatch(Of TEnum As {Structure, New, IComparable, IFormattable, IConvertible}) ( 
	value As TEnum,
	flags As TEnum
) As Boolean
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member IsFlagNotMatch : 
        value : 'TEnum * 
        flags : 'TEnum -> bool  when 'TEnum : struct, new() and IComparable and IFormattable and IConvertible

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: *TEnum*<br />The value.</dd><dt>flags</dt><dd>Type: *TEnum*<br />The bitwise combinations of the flags.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TEnum</dt><dd>The type of the enum.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if the value does not include any bit of the flags.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_EnumHelper">EnumHelper Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
# EnumHelper.AreFlagsDefined(*TEnum*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Determines whether all bits of the flags combination are defined

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static bool AreFlagsDefined<TEnum>(
	TEnum flags
)
where TEnum : struct, new(), IComparable, IFormattable, IConvertible

```

**VB**<br />
``` VB
Public Shared Function AreFlagsDefined(Of TEnum As {Structure, New, IComparable, IFormattable, IConvertible}) ( 
	flags As TEnum
) As Boolean
```

**F#**<br />
``` F#
static member AreFlagsDefined : 
        flags : 'TEnum -> bool  when 'TEnum : struct, new() and IComparable and IFormattable and IConvertible

```


#### Parameters
&nbsp;<dl><dt>flags</dt><dd>Type: *TEnum*<br />The flags to check.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TEnum</dt><dd>The type of the enum.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True, if enum defines all bits of the flags combination.

## See Also


#### Reference
<a href="T_CodeJam_EnumHelper">EnumHelper Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
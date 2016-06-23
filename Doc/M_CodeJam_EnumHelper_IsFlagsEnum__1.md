# EnumHelper.IsFlagsEnum(*TEnum*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Determines whether the enum has flags modifier.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static bool IsFlagsEnum<TEnum>()
where TEnum : struct, new(), IComparable, IFormattable, IConvertible

```

**VB**<br />
``` VB
Public Shared Function IsFlagsEnum(Of TEnum As {Structure, New, IComparable, IFormattable, IConvertible}) As Boolean
```

**F#**<br />
``` F#
static member IsFlagsEnum : unit -> bool  when 'TEnum : struct, new() and IComparable and IFormattable and IConvertible

```


#### Type Parameters
&nbsp;<dl><dt>TEnum</dt><dd>The type of the enum.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True, if the enum is flags enum

## See Also


#### Reference
<a href="T_CodeJam_EnumHelper">EnumHelper Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
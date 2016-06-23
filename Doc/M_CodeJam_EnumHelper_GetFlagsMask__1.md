# EnumHelper.GetFlagsMask(*TEnum*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns a combination of all flags declared in the enum.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static TEnum GetFlagsMask<TEnum>()
where TEnum : struct, new(), IComparable, IFormattable, IConvertible

```

**VB**<br />
``` VB
Public Shared Function GetFlagsMask(Of TEnum As {Structure, New, IComparable, IFormattable, IConvertible}) As TEnum
```

**F#**<br />
``` F#
static member GetFlagsMask : unit -> 'TEnum  when 'TEnum : struct, new() and IComparable and IFormattable and IConvertible

```


#### Type Parameters
&nbsp;<dl><dt>TEnum</dt><dd>The type of the enum.</dd></dl>

#### Return Value
Type: *TEnum*<br />A combination of all flags declared in the enum, or `default(TEnum)` if <a href="M_CodeJam_EnumHelper_IsFlagsEnum__1">IsFlagsEnum(TEnum)()</a> is false.

## See Also


#### Reference
<a href="T_CodeJam_EnumHelper">EnumHelper Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
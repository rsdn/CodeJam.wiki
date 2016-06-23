# EnumHelper.GetValues(*TEnum*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Retrieves an array of the values of the constants in a specified enumeration.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static TEnum[] GetValues<TEnum>()
where TEnum : struct, new(), IComparable, IFormattable, IConvertible

```

**VB**<br />
``` VB
Public Shared Function GetValues(Of TEnum As {Structure, New, IComparable, IFormattable, IConvertible}) As TEnum()
```

**F#**<br />
``` F#
static member GetValues : unit -> 'TEnum[]  when 'TEnum : struct, new() and IComparable and IFormattable and IConvertible

```


#### Type Parameters
&nbsp;<dl><dt>TEnum</dt><dd>The type of the enum.</dd></dl>

#### Return Value
Type: *TEnum*[]<br />An array that contains the values of the constants in enumType.

## See Also


#### Reference
<a href="T_CodeJam_EnumHelper">EnumHelper Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
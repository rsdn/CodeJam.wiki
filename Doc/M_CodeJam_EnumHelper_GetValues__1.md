# EnumHelper.GetValues(*TEnum*) Method 
 

Retrieves an array of the values of the constants in a specified enumeration.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public static TEnum[] GetValues<TEnum>()
where TEnum : struct, new()

```

**VB**<br />
``` VB
Public Shared Function GetValues(Of TEnum As {Structure, New}) As TEnum()
```

**F#**<br />
``` F#
static member GetValues : unit -> 'TEnum[]  when 'TEnum : struct, new()

```


#### Type Parameters
&nbsp;<dl><dt>TEnum</dt><dd>The type of the enum.</dd></dl>

#### Return Value
Type: *TEnum*[]<br />An array that contains the values of the constants in enumType.

## See Also


#### Reference
<a href="T_CodeJam_EnumHelper">EnumHelper Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
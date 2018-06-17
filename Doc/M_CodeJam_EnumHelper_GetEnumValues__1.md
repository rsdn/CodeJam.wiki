# EnumHelper.GetEnumValues(*TEnum*) Method 
 

Gets enum values collection that contains information about enum type and its values.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public static EnumValues GetEnumValues<TEnum>()
where TEnum : struct, new()

```

**VB**<br />
``` VB
Public Shared Function GetEnumValues(Of TEnum As {Structure, New}) As EnumValues
```

**F#**<br />
``` F#
static member GetEnumValues : unit -> EnumValues  when 'TEnum : struct, new()

```


#### Type Parameters
&nbsp;<dl><dt>TEnum</dt><dd>Enum type</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_EnumValues">EnumValues</a><br />The enum values collection.

## See Also


#### Reference
<a href="T_CodeJam_EnumHelper">EnumHelper Class</a><br /><a href="Overload_CodeJam_EnumHelper_GetEnumValues">GetEnumValues Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
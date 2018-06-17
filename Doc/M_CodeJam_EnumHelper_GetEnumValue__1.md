# EnumHelper.GetEnumValue(*TEnum*) Method 
 

Gets metadata about enum value.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public static EnumValue GetEnumValue<TEnum>(
	TEnum value
)
where TEnum : struct, new()

```

**VB**<br />
``` VB
Public Shared Function GetEnumValue(Of TEnum As {Structure, New}) ( 
	value As TEnum
) As EnumValue
```

**F#**<br />
``` F#
static member GetEnumValue : 
        value : 'TEnum -> EnumValue  when 'TEnum : struct, new()

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: *TEnum*<br />Enum value.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TEnum</dt><dd>Enum type</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_EnumValue">EnumValue</a><br />The enum values collection.

## See Also


#### Reference
<a href="T_CodeJam_EnumHelper">EnumHelper Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
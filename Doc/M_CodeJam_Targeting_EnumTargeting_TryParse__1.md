# EnumTargeting.TryParse(*TEnum*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Converts the string representation of the name or numeric value of one or more enumerated constants to an equivalent enumerated object. A parameter specifies whether the operation is case-sensitive. The return value indicates whether the conversion succeeded.

**Namespace:**&nbsp;<a href="N_CodeJam_Targeting">CodeJam.Targeting</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static bool TryParse<TEnum>(
	string value,
	bool ignoreCase,
	out TEnum result
)
where TEnum : struct, new()

```

**VB**<br />
``` VB
Public Shared Function TryParse(Of TEnum As {Structure, New}) ( 
	value As String,
	ignoreCase As Boolean,
	<OutAttribute> ByRef result As TEnum
) As Boolean
```

**F#**<br />
``` F#
static member TryParse : 
        value : string * 
        ignoreCase : bool * 
        result : 'TEnum byref -> bool  when 'TEnum : struct, new()

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The string representation of the enumeration name or underlying value to convert.</dd><dt>ignoreCase</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />`true` to ignore case; `false` to consider case.</dd><dt>result</dt><dd>Type: *TEnum*<br />When this method returns, *result* contains an object of type *TEnum* whose value is represented by *value* if the parse operation succeeds. If the parse operation fails, *result* contains the default value of the underlying type of *TEnum*. Note that this value need not be a member of the *TEnum* enumeration. This parameter is passed uninitialized.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TEnum</dt><dd>The enumeration type to which to convert *value*.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:CodeJam.Targeting.EnumTargeting.TryParse``1(System.String,System.Boolean,``0@)"\]

## See Also


#### Reference
<a href="T_CodeJam_Targeting_EnumTargeting">EnumTargeting Class</a><br /><a href="N_CodeJam_Targeting">CodeJam.Targeting Namespace</a><br />
# EnumCodeExceptions.ArgumentAnyFlagUnset(*TEnum*) Method 
 

Creates  for any bit from flag is not set case.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static ArgumentException ArgumentAnyFlagUnset<TEnum>(
	string argumentName,
	TEnum value,
	TEnum flags
)
where TEnum : struct, new(), IComparable, IFormattable, IConvertible

```

**VB**<br />
``` VB
Public Shared Function ArgumentAnyFlagUnset(Of TEnum As {Structure, New, IComparable, IFormattable, IConvertible}) ( 
	argumentName As String,
	value As TEnum,
	flags As TEnum
) As ArgumentException
```

**F#**<br />
``` F#
static member ArgumentAnyFlagUnset : 
        argumentName : string * 
        value : 'TEnum * 
        flags : 'TEnum -> ArgumentException  when 'TEnum : struct, new() and IComparable and IFormattable and IConvertible

```


#### Parameters
&nbsp;<dl><dt>argumentName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the argument.</dd><dt>value</dt><dd>Type: *TEnum*<br />The value.</dd><dt>flags</dt><dd>Type: *TEnum*<br />The bitwise combinations of the flags.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TEnum</dt><dd>The type of the enum value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a><br />Initialized instance of 

## See Also


#### Reference
<a href="T_CodeJam_EnumCodeExceptions">EnumCodeExceptions Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">System.ArgumentException</a><br /><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">System.ArgumentException</a><br />
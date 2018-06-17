# EnumCodeExceptions.ArgumentFlagUnset(*TEnum*) Method 
 

Creates <a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a> for flag is not set case.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public static ArgumentException ArgumentFlagUnset<TEnum>(
	string argumentName,
	TEnum value,
	TEnum flag
)
where TEnum : struct, new()

```

**VB**<br />
``` VB
Public Shared Function ArgumentFlagUnset(Of TEnum As {Structure, New}) ( 
	argumentName As String,
	value As TEnum,
	flag As TEnum
) As ArgumentException
```

**F#**<br />
``` F#
static member ArgumentFlagUnset : 
        argumentName : string * 
        value : 'TEnum * 
        flag : 'TEnum -> ArgumentException  when 'TEnum : struct, new()

```


#### Parameters
&nbsp;<dl><dt>argumentName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the argument.</dd><dt>value</dt><dd>Type: *TEnum*<br />The value.</dd><dt>flag</dt><dd>Type: *TEnum*<br />The flag.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TEnum</dt><dd>The type of the enum value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a><br />Initialized instance of <a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a>.

## See Also


#### Reference
<a href="T_CodeJam_EnumCodeExceptions">EnumCodeExceptions Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
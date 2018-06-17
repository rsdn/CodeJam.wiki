# EnumCodeExceptions.ArgumentNotDefinedException(*TEnum*) Method 
 

Creates <a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a> for undefined enum value.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public static ArgumentOutOfRangeException ArgumentNotDefinedException<TEnum>(
	string argumentName,
	TEnum value
)
where TEnum : struct, new()

```

**VB**<br />
``` VB
Public Shared Function ArgumentNotDefinedException(Of TEnum As {Structure, New}) ( 
	argumentName As String,
	value As TEnum
) As ArgumentOutOfRangeException
```

**F#**<br />
``` F#
static member ArgumentNotDefinedException : 
        argumentName : string * 
        value : 'TEnum -> ArgumentOutOfRangeException  when 'TEnum : struct, new()

```


#### Parameters
&nbsp;<dl><dt>argumentName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the argument.</dd><dt>value</dt><dd>Type: *TEnum*<br />The value.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TEnum</dt><dd>The type of the enum value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a><br />Initialized instance of <a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a>.

## See Also


#### Reference
<a href="T_CodeJam_EnumCodeExceptions">EnumCodeExceptions Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
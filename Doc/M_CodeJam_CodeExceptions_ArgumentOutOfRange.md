# CodeExceptions.ArgumentOutOfRange Method (String, Int32, Int32, Int32)
 _**\[This is preliminary documentation and is subject to change.\]**_

Creates 

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static ArgumentOutOfRangeException ArgumentOutOfRange(
	string argumentName,
	int value,
	int fromValue,
	int toValue
)
```

**VB**<br />
``` VB
Public Shared Function ArgumentOutOfRange ( 
	argumentName As String,
	value As Integer,
	fromValue As Integer,
	toValue As Integer
) As ArgumentOutOfRangeException
```

**F#**<br />
``` F#
static member ArgumentOutOfRange : 
        argumentName : string * 
        value : int * 
        fromValue : int * 
        toValue : int -> ArgumentOutOfRangeException 

```


#### Parameters
&nbsp;<dl><dt>argumentName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the argument.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The value.</dd><dt>fromValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />From value (inclusive).</dd><dt>toValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />To value (inclusive).</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a><br />Initialized instance of 

## See Also


#### Reference
<a href="T_CodeJam_CodeExceptions">CodeExceptions Class</a><br /><a href="Overload_CodeJam_CodeExceptions_ArgumentOutOfRange">ArgumentOutOfRange Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">System.ArgumentOutOfRangeException</a><br /><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">System.ArgumentOutOfRangeException</a><br />
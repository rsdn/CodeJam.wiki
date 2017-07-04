# CodeExceptions.ArgumentOutOfRange Method (String, Double, Double, Double)
 

Creates 

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static ArgumentOutOfRangeException ArgumentOutOfRange(
	string argumentName,
	double value,
	double fromValue,
	double toValue
)
```

**VB**<br />
``` VB
Public Shared Function ArgumentOutOfRange ( 
	argumentName As String,
	value As Double,
	fromValue As Double,
	toValue As Double
) As ArgumentOutOfRangeException
```

**F#**<br />
``` F#
static member ArgumentOutOfRange : 
        argumentName : string * 
        value : float * 
        fromValue : float * 
        toValue : float -> ArgumentOutOfRangeException 

```


#### Parameters
&nbsp;<dl><dt>argumentName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the argument.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The value.</dd><dt>fromValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />From value (inclusive).</dd><dt>toValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />To value (inclusive).</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a><br />Initialized instance of <a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a>.

## See Also


#### Reference
<a href="T_CodeJam_CodeExceptions">CodeExceptions Class</a><br /><a href="Overload_CodeJam_CodeExceptions_ArgumentOutOfRange">ArgumentOutOfRange Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">System.ArgumentOutOfRangeException</a><br />
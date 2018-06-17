# CodeExceptions.ArgumentNullOrWhiteSpace Method 
 

Creates <a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a> for empty (or whitespace) string.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public static ArgumentException ArgumentNullOrWhiteSpace(
	string argumentName
)
```

**VB**<br />
``` VB
Public Shared Function ArgumentNullOrWhiteSpace ( 
	argumentName As String
) As ArgumentException
```

**F#**<br />
``` F#
static member ArgumentNullOrWhiteSpace : 
        argumentName : string -> ArgumentException 

```


#### Parameters
&nbsp;<dl><dt>argumentName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the argument.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a><br />Initialized instance of <a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a>.

## See Also


#### Reference
<a href="T_CodeJam_CodeExceptions">CodeExceptions Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
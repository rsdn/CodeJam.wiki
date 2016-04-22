# CodeExceptions.IndexOutOfRange Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Creates 

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static IndexOutOfRangeException IndexOutOfRange(
	string argumentName,
	int value,
	int startIndex,
	int length
)
```

**VB**<br />
``` VB
Public Shared Function IndexOutOfRange ( 
	argumentName As String,
	value As Integer,
	startIndex As Integer,
	length As Integer
) As IndexOutOfRangeException
```

**F#**<br />
``` F#
static member IndexOutOfRange : 
        argumentName : string * 
        value : int * 
        startIndex : int * 
        length : int -> IndexOutOfRangeException 

```


#### Parameters
&nbsp;<dl><dt>argumentName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the argument.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The value.</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The start index.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The length.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/77c5xay2" target="_blank">IndexOutOfRangeException</a><br />Initialized instance of 

## See Also


#### Reference
<a href="T_CodeJam_CodeExceptions">CodeExceptions Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/77c5xay2" target="_blank">System.IndexOutOfRangeException</a><br /><a href="http://msdn2.microsoft.com/en-us/library/77c5xay2" target="_blank">System.IndexOutOfRangeException</a><br />
# CodeExceptions.ArgumentOutOfRange(*T*) Method (String, *T*, *T*, *T*)
 _**\[This is preliminary documentation and is subject to change.\]**_

Creates 

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static ArgumentOutOfRangeException ArgumentOutOfRange<T>(
	string argumentName,
	T value,
	T fromValue,
	T toValue
)

```

**VB**<br />
``` VB
Public Shared Function ArgumentOutOfRange(Of T) ( 
	argumentName As String,
	value As T,
	fromValue As T,
	toValue As T
) As ArgumentOutOfRangeException
```

**F#**<br />
``` F#
static member ArgumentOutOfRange : 
        argumentName : string * 
        value : 'T * 
        fromValue : 'T * 
        toValue : 'T -> ArgumentOutOfRangeException 

```


#### Parameters
&nbsp;<dl><dt>argumentName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the argument.</dd><dt>value</dt><dd>Type: *T*<br />The value.</dd><dt>fromValue</dt><dd>Type: *T*<br />From value (inclusive).</dd><dt>toValue</dt><dd>Type: *T*<br />To value (inclusive).</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a><br />Initialized instance of 

## See Also


#### Reference
<a href="T_CodeJam_CodeExceptions">CodeExceptions Class</a><br /><a href="Overload_CodeJam_CodeExceptions_ArgumentOutOfRange">ArgumentOutOfRange Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">System.ArgumentOutOfRangeException</a><br /><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">System.ArgumentOutOfRangeException</a><br />
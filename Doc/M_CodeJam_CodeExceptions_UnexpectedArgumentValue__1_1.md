# CodeExceptions.UnexpectedArgumentValue(*T*) Method (String, *T*, String, Object[])
 _**\[This is preliminary documentation and is subject to change.\]**_

Creates . Used to be thrown from default: switch clause

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static ArgumentOutOfRangeException UnexpectedArgumentValue<T>(
	string argumentName,
	T value,
	string messageFormat,
	params Object[] args
)

```

**VB**<br />
``` VB
Public Shared Function UnexpectedArgumentValue(Of T) ( 
	argumentName As String,
	value As T,
	messageFormat As String,
	ParamArray args As Object()
) As ArgumentOutOfRangeException
```

**F#**<br />
``` F#
static member UnexpectedArgumentValue : 
        argumentName : string * 
        value : 'T * 
        messageFormat : string * 
        args : Object[] -> ArgumentOutOfRangeException 

```


#### Parameters
&nbsp;<dl><dt>argumentName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the argument.</dd><dt>value</dt><dd>Type: *T*<br />The value.</dd><dt>messageFormat</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The message format.</dd><dt>args</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />The arguments.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the value. Auto-inferred.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a><br />Initialized instance of 

## See Also


#### Reference
<a href="T_CodeJam_CodeExceptions">CodeExceptions Class</a><br /><a href="Overload_CodeJam_CodeExceptions_UnexpectedArgumentValue">UnexpectedArgumentValue Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">System.ArgumentOutOfRangeException</a><br /><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">System.ArgumentOutOfRangeException</a><br />
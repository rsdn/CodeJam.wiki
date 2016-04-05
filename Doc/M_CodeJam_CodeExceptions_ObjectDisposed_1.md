# CodeExceptions.ObjectDisposed Method (Type, String, Object[])
 _**\[This is preliminary documentation and is subject to change.\]**_

Throw this if the object is disposed.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static ObjectDisposedException ObjectDisposed(
	Type typeofDisposedObject,
	string messageFormat,
	params Object[] args
)
```

**VB**<br />
``` VB
Public Shared Function ObjectDisposed ( 
	typeofDisposedObject As Type,
	messageFormat As String,
	ParamArray args As Object()
) As ObjectDisposedException
```

**F#**<br />
``` F#
static member ObjectDisposed : 
        typeofDisposedObject : Type * 
        messageFormat : string * 
        args : Object[] -> ObjectDisposedException 

```


#### Parameters
&nbsp;<dl><dt>typeofDisposedObject</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />\[Missing <param name="typeofDisposedObject"/> documentation for "M:CodeJam.CodeExceptions.ObjectDisposed(System.Type,System.String,System.Object[])"\]</dd><dt>messageFormat</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="messageFormat"/> documentation for "M:CodeJam.CodeExceptions.ObjectDisposed(System.Type,System.String,System.Object[])"\]</dd><dt>args</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />\[Missing <param name="args"/> documentation for "M:CodeJam.CodeExceptions.ObjectDisposed(System.Type,System.String,System.Object[])"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a><br />\[Missing <returns> documentation for "M:CodeJam.CodeExceptions.ObjectDisposed(System.Type,System.String,System.Object[])"\]

## See Also


#### Reference
<a href="T_CodeJam_CodeExceptions">CodeExceptions Class</a><br /><a href="Overload_CodeJam_CodeExceptions_ObjectDisposed">ObjectDisposed Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
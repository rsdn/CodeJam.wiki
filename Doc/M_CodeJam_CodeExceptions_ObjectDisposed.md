# CodeExceptions.ObjectDisposed Method (Type)
 _**\[This is preliminary documentation and is subject to change.\]**_

Throw this if the object is disposed.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[StringFormatMethodAttribute("messageFormat")]
[NotNullAttribute]
public static ObjectDisposedException ObjectDisposed(
	[CanBeNullAttribute] Type typeofDisposedObject
)
```

**VB**<br />
``` VB
<StringFormatMethodAttribute("messageFormat")>
<NotNullAttribute>
Public Shared Function ObjectDisposed ( 
	<CanBeNullAttribute> typeofDisposedObject As Type
) As ObjectDisposedException
```

**F#**<br />
``` F#
[<StringFormatMethodAttribute("messageFormat")>]
[<NotNullAttribute>]
static member ObjectDisposed : 
        [<CanBeNullAttribute>] typeofDisposedObject : Type -> ObjectDisposedException 

```


#### Parameters
&nbsp;<dl><dt>typeofDisposedObject</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />\[Missing <param name="typeofDisposedObject"/> documentation for "M:CodeJam.CodeExceptions.ObjectDisposed(System.Type)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a><br />\[Missing <returns> documentation for "M:CodeJam.CodeExceptions.ObjectDisposed(System.Type)"\]

## See Also


#### Reference
<a href="T_CodeJam_CodeExceptions">CodeExceptions Class</a><br /><a href="Overload_CodeJam_CodeExceptions_ObjectDisposed">ObjectDisposed Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
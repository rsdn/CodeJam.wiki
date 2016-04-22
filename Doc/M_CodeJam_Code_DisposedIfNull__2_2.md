# Code.DisposedIfNull(*TResource*, *TDisposable*) Method (*TResource*, *TDisposable*, String, Object[])
 _**\[This is preliminary documentation and is subject to change.\]**_

Assertion for object disposal

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static void DisposedIfNull<TResource, TDisposable>(
	TResource resource,
	TDisposable thisReference,
	string messageFormat,
	params Object[] args
)
where TResource : class
where TDisposable : IDisposable

```

**VB**<br />
``` VB
Public Shared Sub DisposedIfNull(Of TResource As Class, TDisposable As IDisposable) ( 
	resource As TResource,
	thisReference As TDisposable,
	messageFormat As String,
	ParamArray args As Object()
)
```

**F#**<br />
``` F#
static member DisposedIfNull : 
        resource : 'TResource * 
        thisReference : 'TDisposable * 
        messageFormat : string * 
        args : Object[] -> unit  when 'TResource : not struct when 'TDisposable : IDisposable

```


#### Parameters
&nbsp;<dl><dt>resource</dt><dd>Type: *TResource*<br />The resource. Should be not null if the object is not disposed.</dd><dt>thisReference</dt><dd>Type: *TDisposable*<br />The this reference.</dd><dt>messageFormat</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The message format.</dd><dt>args</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />The arguments.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TResource</dt><dd>The type of the resource.</dd><dt>TDisposable</dt><dd>The type of the disposable.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_Code">Code Class</a><br /><a href="Overload_CodeJam_Code_DisposedIfNull">DisposedIfNull Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
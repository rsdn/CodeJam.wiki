# Code.DisposedIf(*TDisposable*) Method (Boolean, *TDisposable*, String)
 _**\[This is preliminary documentation and is subject to change.\]**_

Assertion for object disposal

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static void DisposedIf<TDisposable>(
	bool disposed,
	TDisposable thisReference,
	string message
)
where TDisposable : IDisposable

```

**VB**<br />
``` VB
Public Shared Sub DisposedIf(Of TDisposable As IDisposable) ( 
	disposed As Boolean,
	thisReference As TDisposable,
	message As String
)
```

**F#**<br />
``` F#
static member DisposedIf : 
        disposed : bool * 
        thisReference : 'TDisposable * 
        message : string -> unit  when 'TDisposable : IDisposable

```


#### Parameters
&nbsp;<dl><dt>disposed</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Dispose condition.</dd><dt>thisReference</dt><dd>Type: *TDisposable*<br />The this reference.</dd><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The message.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TDisposable</dt><dd>The type of the disposable.</dd></dl>

## See Also


#### Reference
<a href="T_CodeJam_Code">Code Class</a><br /><a href="Overload_CodeJam_Code_DisposedIf">DisposedIf Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
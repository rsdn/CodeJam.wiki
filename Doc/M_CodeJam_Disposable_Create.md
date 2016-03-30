# Disposable.Create Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Creates <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a> instanse that calls *disposeAction* on disposing.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PureAttribute]
public static Disposable.AnonymousDisposable Create(
	[NotNullAttribute] Action disposeAction
)
```

**VB**<br />
``` VB
<PureAttribute>
Public Shared Function Create ( 
	<NotNullAttribute> disposeAction As Action
) As Disposable.AnonymousDisposable
```

**F#**<br />
``` F#
[<PureAttribute>]
static member Create : 
        [<NotNullAttribute>] disposeAction : Action -> Disposable.AnonymousDisposable 

```


#### Parameters
&nbsp;<dl><dt>disposeAction</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">System.Action</a><br />\[Missing <param name="disposeAction"/> documentation for "M:CodeJam.Disposable.Create(System.Action)"\]</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Disposable_AnonymousDisposable">Disposable.AnonymousDisposable</a><br />\[Missing <returns> documentation for "M:CodeJam.Disposable.Create(System.Action)"\]

## See Also


#### Reference
<a href="T_CodeJam_Disposable">Disposable Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
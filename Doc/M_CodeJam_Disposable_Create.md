# Disposable.Create Method (Action)
 

Creates <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a> instance that calls *disposeAction* on disposing.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public static IDisposable Create(
	Action disposeAction
)
```

**VB**<br />
``` VB
Public Shared Function Create ( 
	disposeAction As Action
) As IDisposable
```

**F#**<br />
``` F#
static member Create : 
        disposeAction : Action -> IDisposable 

```


#### Parameters
&nbsp;<dl><dt>disposeAction</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">System.Action</a><br />The dispose action.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a><br />Instance of <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a> that calls *disposeAction* on disposing.

## See Also


#### Reference
<a href="T_CodeJam_Disposable">Disposable Class</a><br /><a href="Overload_CodeJam_Disposable_Create">Create Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
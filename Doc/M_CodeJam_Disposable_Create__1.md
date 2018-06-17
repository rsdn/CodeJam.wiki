# Disposable.Create(*T*) Method (Action(*T*), *T*)
 

Creates <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a> instance that calls *disposeAction* on disposing.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public static IDisposable Create<T>(
	Action<T> disposeAction,
	T state
)

```

**VB**<br />
``` VB
Public Shared Function Create(Of T) ( 
	disposeAction As Action(Of T),
	state As T
) As IDisposable
```

**F#**<br />
``` F#
static member Create : 
        disposeAction : Action<'T> * 
        state : 'T -> IDisposable 

```


#### Parameters
&nbsp;<dl><dt>disposeAction</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(*T*)<br />The dispose action.</dd><dt>state</dt><dd>Type: *T*<br />A value that contains data for the disposal action.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:CodeJam.Disposable.Create``1(System.Action{``0},``0)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a><br />Instance of <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a> that calls *disposeAction* on disposing.

## See Also


#### Reference
<a href="T_CodeJam_Disposable">Disposable Class</a><br /><a href="Overload_CodeJam_Disposable_Create">Create Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
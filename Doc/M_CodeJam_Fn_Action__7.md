# Fn.Action(*T1*, *T2*, *T3*, *T4*, *T5*, *T6*, *T7*) Method (Action(*T1*, *T2*, *T3*, *T4*, *T5*, *T6*, *T7*))
 _**\[This is preliminary documentation and is subject to change.\]**_

Helper for type inference from the lambda callback.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static Action<T1, T2, T3, T4, T5, T6, T7> Action<T1, T2, T3, T4, T5, T6, T7>(
	Action<T1, T2, T3, T4, T5, T6, T7> action
)

```

**VB**<br />
``` VB
Public Shared Function Action(Of T1, T2, T3, T4, T5, T6, T7) ( 
	action As Action(Of T1, T2, T3, T4, T5, T6, T7)
) As Action(Of T1, T2, T3, T4, T5, T6, T7)
```

**F#**<br />
``` F#
static member Action : 
        action : Action<'T1, 'T2, 'T3, 'T4, 'T5, 'T6, 'T7> -> Action<'T1, 'T2, 'T3, 'T4, 'T5, 'T6, 'T7> 

```


#### Parameters
&nbsp;<dl><dt>action</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd268304" target="_blank">System.Action</a>(*T1*, *T2*, *T3*, *T4*, *T5*, *T6*, *T7*)<br />The lambda callback.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T1</dt><dd>The type of argument #1.</dd><dt>T2</dt><dd>The type of argument #2.</dd><dt>T3</dt><dd>The type of argument #3.</dd><dt>T4</dt><dd>The type of argument #4.</dd><dt>T5</dt><dd>The type of argument #5.</dd><dt>T6</dt><dd>The type of argument #6.</dd><dt>T7</dt><dd>The type of argument #7.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd268304" target="_blank">Action</a>(*T1*, *T2*, *T3*, *T4*, *T5*, *T6*, *T7*)<br />The lambda callback passed.

## See Also


#### Reference
<a href="T_CodeJam_Fn">Fn Class</a><br /><a href="Overload_CodeJam_Fn_Action">Action Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
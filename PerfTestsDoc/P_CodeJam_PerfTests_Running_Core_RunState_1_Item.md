# RunState(*T*).Item Property (IConfig)
 

Returns the running state for the current run.

**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public T this[
	IConfig config
] { get; }
```

**VB**<br />
``` VB
Public ReadOnly Default Property Item ( 
	config As IConfig
) As T
	Get
```

**F#**<br />
``` F#
member Item : 'T with get

```

<br />

#### Parameters
&nbsp;<dl><dt>config</dt><dd>Type: IConfig<br />The config for the current run.</dd></dl>

#### Property Value
Type: <a href="T_CodeJam_PerfTests_Running_Core_RunState_1">*T*</a><br />Run state object for the current run.

#### Return Value
Type: <a href="T_CodeJam_PerfTests_Running_Core_RunState_1">*T*</a><br />Run state object for the current run.

## See Also


#### Reference
<a href="T_CodeJam_PerfTests_Running_Core_RunState_1">RunState(T) Class</a><br /><a href="Overload_CodeJam_PerfTests_Running_Core_RunState_1_Item">Item Overload</a><br /><a href="N_CodeJam_PerfTests_Running_Core">CodeJam.PerfTests.Running.Core Namespace</a><br />
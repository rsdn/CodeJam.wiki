# InterlockedOperations.Initialize Method (Int32, Int32)
 _**\[This is preliminary documentation and is subject to change.\]**_

Initialize the value referenced by *target* in a thread-safe manner. The value is changed to *value* only if the current value is default(int).

**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static int Initialize(
	ref int target,
	int value
)
```

**VB**<br />
``` VB
Public Shared Function Initialize ( 
	ByRef target As Integer,
	value As Integer
) As Integer
```

**F#**<br />
``` F#
static member Initialize : 
        target : int byref * 
        value : int -> int 

```


#### Parameters
&nbsp;<dl><dt>target</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Reference to the target location.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The value to use if the target is equal to default(int).</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The new value referenced by *target*. Note that this is nearly always more useful than the usual return from <a href="http://msdn2.microsoft.com/en-us/library/801kt583" target="_blank">CompareExchange(Int32, Int32, Int32)</a> because it saves another read to *target*.

## See Also


#### Reference
<a href="T_CodeJam_Threading_InterlockedOperations">InterlockedOperations Class</a><br /><a href="Overload_CodeJam_Threading_InterlockedOperations_Initialize">Initialize Overload</a><br /><a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />
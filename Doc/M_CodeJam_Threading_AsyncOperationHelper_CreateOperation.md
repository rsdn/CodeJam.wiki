# AsyncOperationHelper.CreateOperation Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns an <a href="http://msdn2.microsoft.com/en-us/library/a0c2kc7s" target="_blank">AsyncOperation</a> for tracking the duration of a particular asynchronous operation.

**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[NotNullAttribute]
[PureAttribute]
public static AsyncOperation CreateOperation()
```

**VB**<br />
``` VB
<NotNullAttribute>
<PureAttribute>
Public Shared Function CreateOperation As AsyncOperation
```

**F#**<br />
``` F#
[<NotNullAttribute>]
[<PureAttribute>]
static member CreateOperation : unit -> AsyncOperation 

```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a0c2kc7s" target="_blank">AsyncOperation</a><br />An <a href="http://msdn2.microsoft.com/en-us/library/a0c2kc7s" target="_blank">AsyncOperation</a> that you can use to track the duration of an asynchronous method invocation.

## See Also


#### Reference
<a href="T_CodeJam_Threading_AsyncOperationHelper">AsyncOperationHelper Class</a><br /><a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />
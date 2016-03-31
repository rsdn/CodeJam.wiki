# AsyncOperationHelper.PostOperationCompleted Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Ends the lifetime of an asynchronous operation.

**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static void PostOperationCompleted(
	[NotNullAttribute] this AsyncOperation asyncOp,
	[NotNullAttribute][InstantHandleAttribute] Action runner
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub PostOperationCompleted ( 
	<NotNullAttribute> asyncOp As AsyncOperation,
	<NotNullAttribute><InstantHandleAttribute> runner As Action
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member PostOperationCompleted : 
        [<NotNullAttribute>] asyncOp : AsyncOperation * 
        [<NotNullAttribute>][<InstantHandleAttribute>] runner : Action -> unit 

```


#### Parameters
&nbsp;<dl><dt>asyncOp</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a0c2kc7s" target="_blank">System.ComponentModel.AsyncOperation</a><br /></dd><dt>runner</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">System.Action</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> that wraps the delegate to be called when the operation ends.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/a0c2kc7s" target="_blank">AsyncOperation</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Threading_AsyncOperationHelper">AsyncOperationHelper Class</a><br /><a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />
# AsyncOperationHelper.Send(*T*) Method (AsyncOperation, Func(*T*))
 _**\[This is preliminary documentation and is subject to change.\]**_

Invokes a *runner* on the thread or context appropriate for the application model and returns result.

**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static T Send<T>(
	[NotNullAttribute] this AsyncOperation asyncOp,
	[NotNullAttribute] Func<T> runner
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Send(Of T) ( 
	<NotNullAttribute> asyncOp As AsyncOperation,
	<NotNullAttribute> runner As Func(Of T)
) As T
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Send : 
        [<NotNullAttribute>] asyncOp : AsyncOperation * 
        [<NotNullAttribute>] runner : Func<'T> -> 'T 

```


#### Parameters
&nbsp;<dl><dt>asyncOp</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a0c2kc7s" target="_blank">System.ComponentModel.AsyncOperation</a><br /></dd><dt>runner</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">System.Func</a>(*T*)<br />A <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func(TResult)</a> that wraps the delegate to be called when the operation ends.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /></dl>

#### Return Value
Type: *T*<br />\[Missing <returns> documentation for "M:CodeJam.Threading.AsyncOperationHelper.Send``1(System.ComponentModel.AsyncOperation,System.Func{``0})"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/a0c2kc7s" target="_blank">AsyncOperation</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Threading_AsyncOperationHelper">AsyncOperationHelper Class</a><br /><a href="Overload_CodeJam_Threading_AsyncOperationHelper_Send">Send Overload</a><br /><a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />
# ParallelExtensions.RunInParallel Method (IEnumerable(Action), Int32, String)
 _**\[This is preliminary documentation and is subject to change.\]**_

Runs in parallel provided source of actions.

**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static void RunInParallel(
	[NotNullAttribute][InstantHandleAttribute] this IEnumerable<Action> source,
	int parallelCount,
	string processName = "ParallelProcess"
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub RunInParallel ( 
	<NotNullAttribute><InstantHandleAttribute> source As IEnumerable(Of Action),
	parallelCount As Integer,
	Optional processName As String = "ParallelProcess"
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member RunInParallel : 
        [<NotNullAttribute>][<InstantHandleAttribute>] source : IEnumerable<Action> * 
        parallelCount : int * 
        ?processName : string 
(* Defaults:
        let _processName = defaultArg processName "ParallelProcess"
*)
-> unit 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>)<br />Actions to run.</dd><dt>parallelCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />number of threads to use.</dd><dt>processName (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Process name pattern.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Threading_ParallelExtensions">ParallelExtensions Class</a><br /><a href="Overload_CodeJam_Threading_ParallelExtensions_RunInParallel">RunInParallel Overload</a><br /><a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />
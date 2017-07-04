# ParallelExtensions.RunInParallel(*T*) Method (IEnumerable(*T*), Int32, Action(*T*), String)
 

Runs in parallel actions for provided data source.

**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static void RunInParallel<T>(
	this IEnumerable<T> source,
	int parallelCount,
	Action<T> action,
	string processName = "ParallelProcess"
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub RunInParallel(Of T) ( 
	source As IEnumerable(Of T),
	parallelCount As Integer,
	action As Action(Of T),
	Optional processName As String = "ParallelProcess"
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member RunInParallel : 
        source : IEnumerable<'T> * 
        parallelCount : int * 
        action : Action<'T> * 
        ?processName : string 
(* Defaults:
        let _processName = defaultArg processName "ParallelProcess"
*)
-> unit 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*T*)<br />Source to run.</dd><dt>parallelCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />number of threads to use.</dd><dt>action</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(*T*)<br />Action to run.</dd><dt>processName (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Process name.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:CodeJam.Threading.ParallelExtensions.RunInParallel``1(System.Collections.Generic.IEnumerable{``0},System.Int32,System.Action{``0},System.String)"\]</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Threading_ParallelExtensions">ParallelExtensions Class</a><br /><a href="Overload_CodeJam_Threading_ParallelExtensions_RunInParallel">RunInParallel Overload</a><br /><a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />
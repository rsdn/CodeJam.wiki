# ParallelExtensions.RunInParallel(*TSource*, *TTarget*) Method (IEnumerable(*TSource*), Int32, Func(*TSource*, *TTarget*), Int32, Action(*TTarget*), String)
 

Implements Provider-Consumer pattern.

**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static void RunInParallel<TSource, TTarget>(
	this IEnumerable<TSource> source,
	int providerCount,
	Func<TSource, TTarget> providerFunc,
	int consumerCount,
	Action<TTarget> consumerAction,
	string processName = "ParallelProcess"
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub RunInParallel(Of TSource, TTarget) ( 
	source As IEnumerable(Of TSource),
	providerCount As Integer,
	providerFunc As Func(Of TSource, TTarget),
	consumerCount As Integer,
	consumerAction As Action(Of TTarget),
	Optional processName As String = "ParallelProcess"
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member RunInParallel : 
        source : IEnumerable<'TSource> * 
        providerCount : int * 
        providerFunc : Func<'TSource, 'TTarget> * 
        consumerCount : int * 
        consumerAction : Action<'TTarget> * 
        ?processName : string 
(* Defaults:
        let _processName = defaultArg processName "ParallelProcess"
*)
-> unit 

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(*TSource*)<br />Incoming data.</dd><dt>providerCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of provider threads.</dd><dt>providerFunc</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TSource*, *TTarget*)<br />Provider function</dd><dt>consumerCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of consumer threads.</dd><dt>consumerAction</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(*TTarget*)<br />Consumer action.</dd><dt>processName (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Process name pattern.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TSource</dt><dd>\[Missing <typeparam name="TSource"/> documentation for "M:CodeJam.Threading.ParallelExtensions.RunInParallel``2(System.Collections.Generic.IEnumerable{``0},System.Int32,System.Func{``0,``1},System.Int32,System.Action{``1},System.String)"\]</dd><dt>TTarget</dt><dd>\[Missing <typeparam name="TTarget"/> documentation for "M:CodeJam.Threading.ParallelExtensions.RunInParallel``2(System.Collections.Generic.IEnumerable{``0},System.Int32,System.Func{``0,``1},System.Int32,System.Action{``1},System.String)"\]</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(*TSource*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Threading_ParallelExtensions">ParallelExtensions Class</a><br /><a href="Overload_CodeJam_Threading_ParallelExtensions_RunInParallel">RunInParallel Overload</a><br /><a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />
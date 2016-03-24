# ThreadingExtensions.Memoize(*TArg*, *TResult*) Method (Func(*TArg*, *TResult*), IEqualityComparer(*TArg*))
 _**\[This is preliminary documentation and is subject to change.\]**_

Caches function value for specific argument.

**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static Func<TArg, TResult> Memoize<TArg, TResult>(
	this Func<TArg, TResult> func,
	IEqualityComparer<TArg> comparer
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Memoize(Of TArg, TResult) ( 
	func As Func(Of TArg, TResult),
	comparer As IEqualityComparer(Of TArg)
) As Func(Of TArg, TResult)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Memoize : 
        func : Func<'TArg, 'TResult> * 
        comparer : IEqualityComparer<'TArg> -> Func<'TArg, 'TResult> 

```


#### Parameters
&nbsp;<dl><dt>func</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*TArg*, *TResult*)<br />Function to memoize.</dd><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">System.Collections.Generic.IEqualityComparer</a>(*TArg*)<br />Argument comparer</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TArg</dt><dd>Type of argument</dd><dt>TResult</dt><dd>Type of result</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(*TArg*, *TResult*)<br />Memoized function

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(*TArg*, *TResult*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Threading_ThreadingExtensions">ThreadingExtensions Class</a><br /><a href="Overload_CodeJam_Threading_ThreadingExtensions_Memoize">Memoize Overload</a><br /><a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />
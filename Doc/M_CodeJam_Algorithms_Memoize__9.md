# Algorithms.Memoize(*TArg1*, *TArg2*, *TArg3*, *TArg4*, *TArg5*, *TArg6*, *TArg7*, *TArg8*, *TResult*) Method (Func(*TArg1*, *TArg2*, *TArg3*, *TArg4*, *TArg5*, *TArg6*, *TArg7*, *TArg8*, *TResult*), Boolean)
 _**\[This is preliminary documentation and is subject to change.\]**_

Caches function value for specific arguments.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static Func<TArg1, TArg2, TArg3, TArg4, TArg5, TArg6, TArg7, TArg8, TResult> Memoize<TArg1, TArg2, TArg3, TArg4, TArg5, TArg6, TArg7, TArg8, TResult>(
	this Func<TArg1, TArg2, TArg3, TArg4, TArg5, TArg6, TArg7, TArg8, TResult> func,
	bool threadSafe = false
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Memoize(Of TArg1, TArg2, TArg3, TArg4, TArg5, TArg6, TArg7, TArg8, TResult) ( 
	func As Func(Of TArg1, TArg2, TArg3, TArg4, TArg5, TArg6, TArg7, TArg8, TResult),
	Optional threadSafe As Boolean = false
) As Func(Of TArg1, TArg2, TArg3, TArg4, TArg5, TArg6, TArg7, TArg8, TResult)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Memoize : 
        func : Func<'TArg1, 'TArg2, 'TArg3, 'TArg4, 'TArg5, 'TArg6, 'TArg7, 'TArg8, 'TResult> * 
        ?threadSafe : bool 
(* Defaults:
        let _threadSafe = defaultArg threadSafe false
*)
-> Func<'TArg1, 'TArg2, 'TArg3, 'TArg4, 'TArg5, 'TArg6, 'TArg7, 'TArg8, 'TResult> 

```


#### Parameters
&nbsp;<dl><dt>func</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd267613" target="_blank">System.Func</a>(*TArg1*, *TArg2*, *TArg3*, *TArg4*, *TArg5*, *TArg6*, *TArg7*, *TArg8*, *TResult*)<br />Function to memoize.</dd><dt>threadSafe (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />If true - returns thread safe implementation</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TArg1</dt><dd>Type of argument 1</dd><dt>TArg2</dt><dd>Type of argument 2</dd><dt>TArg3</dt><dd>Type of argument 3</dd><dt>TArg4</dt><dd>Type of argument 4</dd><dt>TArg5</dt><dd>Type of argument 5</dd><dt>TArg6</dt><dd>Type of argument 6</dd><dt>TArg7</dt><dd>Type of argument 7</dd><dt>TArg8</dt><dd>Type of argument 8</dd><dt>TResult</dt><dd>Type of result</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd267613" target="_blank">Func</a>(*TArg1*, *TArg2*, *TArg3*, *TArg4*, *TArg5*, *TArg6*, *TArg7*, *TArg8*, *TResult*)<br />Memoized function

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/dd267613" target="_blank">Func</a>(*TArg1*, *TArg2*, *TArg3*, *TArg4*, *TArg5*, *TArg6*, *TArg7*, *TArg8*, *TResult*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Algorithms">Algorithms Class</a><br /><a href="Overload_CodeJam_Algorithms_Memoize">Memoize Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
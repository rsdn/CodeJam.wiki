# Fn.Func(*TResult*) Method (Func(*TResult*))
 _**\[This is preliminary documentation and is subject to change.\]**_

Helper for type inference from the lambda callback.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static Func<TResult> Func<TResult>(
	Func<TResult> func
)

```

**VB**<br />
``` VB
Public Shared Function Func(Of TResult) ( 
	func As Func(Of TResult)
) As Func(Of TResult)
```

**F#**<br />
``` F#
static member Func : 
        func : Func<'TResult> -> Func<'TResult> 

```


#### Parameters
&nbsp;<dl><dt>func</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">System.Func</a>(*TResult*)<br />The lambda callback.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TResult</dt><dd>The result type.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a>(*TResult*)<br />The lambda callback passed.

## See Also


#### Reference
<a href="T_CodeJam_Fn">Fn Class</a><br /><a href="Overload_CodeJam_Fn_Func">Func Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
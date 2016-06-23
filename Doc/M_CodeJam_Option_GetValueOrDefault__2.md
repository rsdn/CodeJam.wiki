# Option.GetValueOrDefault(*T*, *TResult*) Method (IOption(*T*), Func(IOption(*T*), *TResult*), Func(*TResult*))
 _**\[This is preliminary documentation and is subject to change.\]**_

Calls *someSelector* if *option* has value, and *noneSelector* otherwise.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static TResult GetValueOrDefault<T, TResult>(
	this IOption<T> option,
	Func<IOption<T>, TResult> someSelector,
	Func<TResult> noneSelector
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetValueOrDefault(Of T, TResult) ( 
	option As IOption(Of T),
	someSelector As Func(Of IOption(Of T), TResult),
	noneSelector As Func(Of TResult)
) As TResult
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member GetValueOrDefault : 
        option : IOption<'T> * 
        someSelector : Func<IOption<'T>, 'TResult> * 
        noneSelector : Func<'TResult> -> 'TResult 

```


#### Parameters
&nbsp;<dl><dt>option</dt><dd>Type: <a href="T_CodeJam_IOption_1">CodeJam.IOption</a>(*T*)<br /><a href="T_CodeJam_Option">Option</a> instance to match.</dd><dt>someSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_CodeJam_IOption_1">IOption</a>(*T*), *TResult*)<br />Function if value exists.</dd><dt>noneSelector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">System.Func</a>(*TResult*)<br />Function if no value.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of value</dd><dt>TResult</dt><dd>Type of result</dd></dl>

#### Return Value
Type: *TResult*<br />Result of matched function

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_IOption_1">IOption</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Option">Option Class</a><br /><a href="Overload_CodeJam_Option_GetValueOrDefault">GetValueOrDefault Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
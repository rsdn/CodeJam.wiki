# ValueOption.With(*T*, *TResult*) Method (ValueOption(*T*), Func(*T*, *TResult*), Func(*TResult*))
 _**\[This is preliminary documentation and is subject to change.\]**_

Converts *option* value to another option with *selectFunc*.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static ValueOption<TResult> With<T, TResult>(
	this ValueOption<T> option,
	Func<T, TResult> selectFunc,
	Func<TResult> defaultFunc
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function With(Of T, TResult) ( 
	option As ValueOption(Of T),
	selectFunc As Func(Of T, TResult),
	defaultFunc As Func(Of TResult)
) As ValueOption(Of TResult)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member With : 
        option : ValueOption<'T> * 
        selectFunc : Func<'T, 'TResult> * 
        defaultFunc : Func<'TResult> -> ValueOption<'TResult> 

```


#### Parameters
&nbsp;<dl><dt>option</dt><dd>Type: <a href="T_CodeJam_ValueOption_1">CodeJam.ValueOption</a>(*T*)<br /><a href="T_CodeJam_ValueOption">ValueOption</a> instance to match.</dd><dt>selectFunc</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*T*, *TResult*)<br />Function to map value</dd><dt>defaultFunc</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">System.Func</a>(*TResult*)<br />Function to return default value.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of value</dd><dt>TResult</dt><dd>Type of result</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_ValueOption_1">ValueOption</a>(*TResult*)<br />Converted by *selectFunc* value, or option with value returned by *defaultFunc*, if *option* has no value.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_ValueOption_1">ValueOption</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_ValueOption">ValueOption Class</a><br /><a href="Overload_CodeJam_ValueOption_With">With Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
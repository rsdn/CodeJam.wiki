# OptionExtensions.Match(*T*, *TResult*) Method (Option(*T*), Func(Option(*T*), *TResult*), Func(*TResult*))
 _**\[This is preliminary documentation and is subject to change.\]**_

Calls *someFunc* if *option* has value, and *noneFunc* otherwise.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PureAttribute]
public static TResult Match<T, TResult>(
	this Option<T> option,
	[InstantHandleAttribute] Func<Option<T>, TResult> someFunc,
	[InstantHandleAttribute] Func<TResult> noneFunc
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
<PureAttribute>
Public Shared Function Match(Of T, TResult) ( 
	option As Option(Of T),
	<InstantHandleAttribute> someFunc As Func(Of Option(Of T), TResult),
	<InstantHandleAttribute> noneFunc As Func(Of TResult)
) As TResult
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<PureAttribute>]
static member Match : 
        option : Option<'T> * 
        [<InstantHandleAttribute>] someFunc : Func<Option<'T>, 'TResult> * 
        [<InstantHandleAttribute>] noneFunc : Func<'TResult> -> 'TResult 

```


#### Parameters
&nbsp;<dl><dt>option</dt><dd>Type: <a href="T_CodeJam_Option_1">CodeJam.Option</a>(*T*)<br />\[Missing <param name="option"/> documentation for "M:CodeJam.OptionExtensions.Match``2(CodeJam.Option{``0},System.Func{CodeJam.Option{``0},``1},System.Func{``1})"\]</dd><dt>someFunc</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_CodeJam_Option_1">Option</a>(*T*), *TResult*)<br />\[Missing <param name="someFunc"/> documentation for "M:CodeJam.OptionExtensions.Match``2(CodeJam.Option{``0},System.Func{CodeJam.Option{``0},``1},System.Func{``1})"\]</dd><dt>noneFunc</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">System.Func</a>(*TResult*)<br />\[Missing <param name="noneFunc"/> documentation for "M:CodeJam.OptionExtensions.Match``2(CodeJam.Option{``0},System.Func{CodeJam.Option{``0},``1},System.Func{``1})"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /><dt>TResult</dt><dd /></dl>

#### Return Value
Type: *TResult*<br />\[Missing <returns> documentation for "M:CodeJam.OptionExtensions.Match``2(CodeJam.Option{``0},System.Func{CodeJam.Option{``0},``1},System.Func{``1})"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_Option_1">Option</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_OptionExtensions">OptionExtensions Class</a><br /><a href="Overload_CodeJam_OptionExtensions_Match">Match Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
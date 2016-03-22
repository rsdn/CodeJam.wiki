# OptionExtensions.Map(*T*, *TResult*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Converts *option* value to another option with *selectFunc*.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static Option<TResult> Map<T, TResult>(
	this Option<T> option,
	Func<T, TResult> selectFunc
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Map(Of T, TResult) ( 
	option As Option(Of T),
	selectFunc As Func(Of T, TResult)
) As Option(Of TResult)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Map : 
        option : Option<'T> * 
        selectFunc : Func<'T, 'TResult> -> Option<'TResult> 

```


#### Parameters
&nbsp;<dl><dt>option</dt><dd>Type: <a href="T_CodeJam_Option_1">CodeJam.Option</a>(*T*)<br />\[Missing <param name="option"/> documentation for "M:CodeJam.OptionExtensions.Map``2(CodeJam.Option{``0},System.Func{``0,``1})"\]</dd><dt>selectFunc</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(*T*, *TResult*)<br />\[Missing <param name="selectFunc"/> documentation for "M:CodeJam.OptionExtensions.Map``2(CodeJam.Option{``0},System.Func{``0,``1})"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:CodeJam.OptionExtensions.Map``2(CodeJam.Option{``0},System.Func{``0,``1})"\]</dd><dt>TResult</dt><dd>\[Missing <typeparam name="TResult"/> documentation for "M:CodeJam.OptionExtensions.Map``2(CodeJam.Option{``0},System.Func{``0,``1})"\]</dd></dl>

#### Return Value
Type: <a href="T_CodeJam_Option_1">Option</a>(*TResult*)<br />\[Missing <returns> documentation for "M:CodeJam.OptionExtensions.Map``2(CodeJam.Option{``0},System.Func{``0,``1})"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_Option_1">Option</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_OptionExtensions">OptionExtensions Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
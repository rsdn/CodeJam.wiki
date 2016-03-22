# OptionExtensions.Match(*T*) Method (Option(*T*), Action(Option(*T*)), Action)
 _**\[This is preliminary documentation and is subject to change.\]**_

Calls *someAction* if *option* has value, and *noneAction* otherwise.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static void Match<T>(
	this Option<T> option,
	Action<Option<T>> someAction,
	Action noneAction
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Sub Match(Of T) ( 
	option As Option(Of T),
	someAction As Action(Of Option(Of T)),
	noneAction As Action
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Match : 
        option : Option<'T> * 
        someAction : Action<Option<'T>> * 
        noneAction : Action -> unit 

```


#### Parameters
&nbsp;<dl><dt>option</dt><dd>Type: <a href="T_CodeJam_Option_1">CodeJam.Option</a>(*T*)<br />\[Missing <param name="option"/> documentation for "M:CodeJam.OptionExtensions.Match``1(CodeJam.Option{``0},System.Action{CodeJam.Option{``0}},System.Action)"\]</dd><dt>someAction</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="T_CodeJam_Option_1">Option</a>(*T*))<br />\[Missing <param name="someAction"/> documentation for "M:CodeJam.OptionExtensions.Match``1(CodeJam.Option{``0},System.Action{CodeJam.Option{``0}},System.Action)"\]</dd><dt>noneAction</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">System.Action</a><br />\[Missing <param name="noneAction"/> documentation for "M:CodeJam.OptionExtensions.Match``1(CodeJam.Option{``0},System.Action{CodeJam.Option{``0}},System.Action)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:CodeJam.OptionExtensions.Match``1(CodeJam.Option{``0},System.Action{CodeJam.Option{``0}},System.Action)"\]</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_Option_1">Option</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_OptionExtensions">OptionExtensions Class</a><br /><a href="Overload_CodeJam_OptionExtensions_Match">Match Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
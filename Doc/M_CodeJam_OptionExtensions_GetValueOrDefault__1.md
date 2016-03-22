# OptionExtensions.GetValueOrDefault(*T*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns value of *option*, or *defaultValue* if *option* hasn't it.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static T GetValueOrDefault<T>(
	this Option<T> option,
	T defaultValue = null
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetValueOrDefault(Of T) ( 
	option As Option(Of T),
	Optional defaultValue As T = Nothing
) As T
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member GetValueOrDefault : 
        option : Option<'T> * 
        ?defaultValue : 'T 
(* Defaults:
        let _defaultValue = defaultArg defaultValue null
*)
-> 'T 

```


#### Parameters
&nbsp;<dl><dt>option</dt><dd>Type: <a href="T_CodeJam_Option_1">CodeJam.Option</a>(*T*)<br />\[Missing <param name="option"/> documentation for "M:CodeJam.OptionExtensions.GetValueOrDefault``1(CodeJam.Option{``0},``0)"\]</dd><dt>defaultValue (Optional)</dt><dd>Type: *T*<br />\[Missing <param name="defaultValue"/> documentation for "M:CodeJam.OptionExtensions.GetValueOrDefault``1(CodeJam.Option{``0},``0)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:CodeJam.OptionExtensions.GetValueOrDefault``1(CodeJam.Option{``0},``0)"\]</dd></dl>

#### Return Value
Type: *T*<br />\[Missing <returns> documentation for "M:CodeJam.OptionExtensions.GetValueOrDefault``1(CodeJam.Option{``0},``0)"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_Option_1">Option</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_OptionExtensions">OptionExtensions Class</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
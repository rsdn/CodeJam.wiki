# Option.GetValueOrDefault(*T*) Method (IOption(*T*), *T*)
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns value of *option*, or *defaultValue* if *option* hasn't it.

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static T GetValueOrDefault<T>(
	this IOption<T> option,
	T defaultValue = null
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function GetValueOrDefault(Of T) ( 
	option As IOption(Of T),
	Optional defaultValue As T = Nothing
) As T
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member GetValueOrDefault : 
        option : IOption<'T> * 
        ?defaultValue : 'T 
(* Defaults:
        let _defaultValue = defaultArg defaultValue null
*)
-> 'T 

```


#### Parameters
&nbsp;<dl><dt>option</dt><dd>Type: <a href="T_CodeJam_IOption_1">CodeJam.IOption</a>(*T*)<br /><a href="T_CodeJam_Option">Option</a> instance.</dd><dt>defaultValue (Optional)</dt><dd>Type: *T*<br />Default value.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of value</dd></dl>

#### Return Value
Type: *T*<br />Value, or *defaultValue* if *option* has no value.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_CodeJam_IOption_1">IOption</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_CodeJam_Option">Option Class</a><br /><a href="Overload_CodeJam_Option_GetValueOrDefault">GetValueOrDefault Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
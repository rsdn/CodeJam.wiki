# DebugCode.NotNull(*T*) Method (*T*, String)
 _**\[This is preliminary documentation and is subject to change.\]**_

Ensures that *arg* != `null`

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[ConditionalAttribute("DEBUG")]
[AssertionMethodAttribute]
public static void NotNull<T>(
	[CanBeNullAttribute][NoEnumerationAttribute] T arg,
	[NotNullAttribute][InvokerParameterNameAttribute] string argName
)
where T : class

```

**VB**<br />
``` VB
<ConditionalAttribute("DEBUG")>
<AssertionMethodAttribute>
Public Shared Sub NotNull(Of T As Class) ( 
	<CanBeNullAttribute><NoEnumerationAttribute> arg As T,
	<NotNullAttribute><InvokerParameterNameAttribute> argName As String
)
```

**F#**<br />
``` F#
[<ConditionalAttribute("DEBUG")>]
[<AssertionMethodAttribute>]
static member NotNull : 
        [<CanBeNullAttribute>][<NoEnumerationAttribute>] arg : 'T * 
        [<NotNullAttribute>][<InvokerParameterNameAttribute>] argName : string -> unit  when 'T : not struct

```


#### Parameters
&nbsp;<dl><dt>arg</dt><dd>Type: *T*<br />\[Missing <param name="arg"/> documentation for "M:CodeJam.DebugCode.NotNull``1(``0,System.String)"\]</dd><dt>argName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="argName"/> documentation for "M:CodeJam.DebugCode.NotNull``1(``0,System.String)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /></dl>

## See Also


#### Reference
<a href="T_CodeJam_DebugCode">DebugCode Class</a><br /><a href="Overload_CodeJam_DebugCode_NotNull">NotNull Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
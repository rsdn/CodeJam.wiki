# DebugCode.NotNull(*T*) Method (Nullable(*T*), String)
 _**\[This is preliminary documentation and is subject to change.\]**_

Ensures that *arg* != `null`

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[AssertionMethodAttribute]
public static void NotNull<T>(
	[CanBeNullAttribute] Nullable<T> arg,
	[NotNullAttribute][InvokerParameterNameAttribute] string argName
)
where T : struct, new()

```

**VB**<br />
``` VB
<AssertionMethodAttribute>
Public Shared Sub NotNull(Of T As {Structure, New}) ( 
	<CanBeNullAttribute> arg As Nullable(Of T),
	<NotNullAttribute><InvokerParameterNameAttribute> argName As String
)
```

**F#**<br />
``` F#
[<AssertionMethodAttribute>]
static member NotNull : 
        [<CanBeNullAttribute>] arg : Nullable<'T> * 
        [<NotNullAttribute>][<InvokerParameterNameAttribute>] argName : string -> unit  when 'T : struct, new()

```


#### Parameters
&nbsp;<dl><dt>arg</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">System.Nullable</a>(*T*)<br />\[Missing <param name="arg"/> documentation for "M:CodeJam.DebugCode.NotNull``1(System.Nullable{``0},System.String)"\]</dd><dt>argName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="argName"/> documentation for "M:CodeJam.DebugCode.NotNull``1(System.Nullable{``0},System.String)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /></dl>

## See Also


#### Reference
<a href="T_CodeJam_DebugCode">DebugCode Class</a><br /><a href="Overload_CodeJam_DebugCode_NotNull">NotNull Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
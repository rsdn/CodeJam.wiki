# Code.DisposedIf(*TDisposable*) Method (Boolean, *TDisposable*, String, Object[])
 _**\[This is preliminary documentation and is subject to change.\]**_

Assertion for object disposal

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[AssertionMethodAttribute]
[StringFormatMethodAttribute("messageFormat")]
public static void DisposedIf<TDisposable>(
	bool disposed,
	[NotNullAttribute] TDisposable thisReference,
	[NotNullAttribute] string messageFormat,
	[CanBeNullAttribute] params Object[] args
)
where TDisposable : IDisposable

```

**VB**<br />
``` VB
<AssertionMethodAttribute>
<StringFormatMethodAttribute("messageFormat")>
Public Shared Sub DisposedIf(Of TDisposable As IDisposable) ( 
	disposed As Boolean,
	<NotNullAttribute> thisReference As TDisposable,
	<NotNullAttribute> messageFormat As String,
	<CanBeNullAttribute> ParamArray args As Object()
)
```

**F#**<br />
``` F#
[<AssertionMethodAttribute>]
[<StringFormatMethodAttribute("messageFormat")>]
static member DisposedIf : 
        disposed : bool * 
        [<NotNullAttribute>] thisReference : 'TDisposable * 
        [<NotNullAttribute>] messageFormat : string * 
        [<CanBeNullAttribute>] args : Object[] -> unit  when 'TDisposable : IDisposable

```


#### Parameters
&nbsp;<dl><dt>disposed</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />\[Missing <param name="disposed"/> documentation for "M:CodeJam.Code.DisposedIf``1(System.Boolean,``0,System.String,System.Object[])"\]</dd><dt>thisReference</dt><dd>Type: *TDisposable*<br />\[Missing <param name="thisReference"/> documentation for "M:CodeJam.Code.DisposedIf``1(System.Boolean,``0,System.String,System.Object[])"\]</dd><dt>messageFormat</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="messageFormat"/> documentation for "M:CodeJam.Code.DisposedIf``1(System.Boolean,``0,System.String,System.Object[])"\]</dd><dt>args</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />\[Missing <param name="args"/> documentation for "M:CodeJam.Code.DisposedIf``1(System.Boolean,``0,System.String,System.Object[])"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TDisposable</dt><dd /></dl>

## See Also


#### Reference
<a href="T_CodeJam_Code">Code Class</a><br /><a href="Overload_CodeJam_Code_DisposedIf">DisposedIf Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
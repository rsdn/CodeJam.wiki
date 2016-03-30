# Code.DisposedIfNull(*TResource*, *TDisposable*) Method (*TResource*, *TDisposable*, String, Object[])
 _**\[This is preliminary documentation and is subject to change.\]**_

Assertion for object disposal

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[AssertionMethodAttribute]
[StringFormatMethodAttribute("messageFormat")]
public static void DisposedIfNull<TResource, TDisposable>(
	TResource resource,
	[NotNullAttribute] TDisposable thisReference,
	[NotNullAttribute] string messageFormat,
	[CanBeNullAttribute] params Object[] args
)
where TResource : class
where TDisposable : IDisposable

```

**VB**<br />
``` VB
<AssertionMethodAttribute>
<StringFormatMethodAttribute("messageFormat")>
Public Shared Sub DisposedIfNull(Of TResource As Class, TDisposable As IDisposable) ( 
	resource As TResource,
	<NotNullAttribute> thisReference As TDisposable,
	<NotNullAttribute> messageFormat As String,
	<CanBeNullAttribute> ParamArray args As Object()
)
```

**F#**<br />
``` F#
[<AssertionMethodAttribute>]
[<StringFormatMethodAttribute("messageFormat")>]
static member DisposedIfNull : 
        resource : 'TResource * 
        [<NotNullAttribute>] thisReference : 'TDisposable * 
        [<NotNullAttribute>] messageFormat : string * 
        [<CanBeNullAttribute>] args : Object[] -> unit  when 'TResource : not struct when 'TDisposable : IDisposable

```


#### Parameters
&nbsp;<dl><dt>resource</dt><dd>Type: *TResource*<br />\[Missing <param name="resource"/> documentation for "M:CodeJam.Code.DisposedIfNull``2(``0,``1,System.String,System.Object[])"\]</dd><dt>thisReference</dt><dd>Type: *TDisposable*<br />\[Missing <param name="thisReference"/> documentation for "M:CodeJam.Code.DisposedIfNull``2(``0,``1,System.String,System.Object[])"\]</dd><dt>messageFormat</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="messageFormat"/> documentation for "M:CodeJam.Code.DisposedIfNull``2(``0,``1,System.String,System.Object[])"\]</dd><dt>args</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />\[Missing <param name="args"/> documentation for "M:CodeJam.Code.DisposedIfNull``2(``0,``1,System.String,System.Object[])"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TResource</dt><dd /><dt>TDisposable</dt><dd /></dl>

## See Also


#### Reference
<a href="T_CodeJam_Code">Code Class</a><br /><a href="Overload_CodeJam_Code_DisposedIfNull">DisposedIfNull Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br />
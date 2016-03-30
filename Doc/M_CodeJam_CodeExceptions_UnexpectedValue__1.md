# CodeExceptions.UnexpectedValue(*T*) Method (*T*)
 _**\[This is preliminary documentation and is subject to change.\]**_

Creates . Used to be thrown from the default: switch clause

**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[NotNullAttribute]
public static InvalidOperationException UnexpectedValue<T>(
	[CanBeNullAttribute] T value
)

```

**VB**<br />
``` VB
<NotNullAttribute>
Public Shared Function UnexpectedValue(Of T) ( 
	<CanBeNullAttribute> value As T
) As InvalidOperationException
```

**F#**<br />
``` F#
[<NotNullAttribute>]
static member UnexpectedValue : 
        [<CanBeNullAttribute>] value : 'T -> InvalidOperationException 

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: *T*<br />\[Missing <param name="value"/> documentation for "M:CodeJam.CodeExceptions.UnexpectedValue``1(``0)"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a><br />\[Missing <returns> documentation for "M:CodeJam.CodeExceptions.UnexpectedValue``1(``0)"\]

## See Also


#### Reference
<a href="T_CodeJam_CodeExceptions">CodeExceptions Class</a><br /><a href="Overload_CodeJam_CodeExceptions_UnexpectedValue">UnexpectedValue Overload</a><br /><a href="N_CodeJam">CodeJam Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">System.InvalidOperationException</a><br />
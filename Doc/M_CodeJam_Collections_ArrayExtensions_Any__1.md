# ArrayExtensions.Any(*T*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Checks if any element in array exists.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static bool Any<T>(
	this T[] array
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Any(Of T) ( 
	array As T()
) As Boolean
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Any : 
        array : 'T[] -> bool 

```


#### Parameters
&nbsp;<dl><dt>array</dt><dd>Type: *T*[]<br />\[Missing <param name="array"/> documentation for "M:CodeJam.Collections.ArrayExtensions.Any``1(``0[])"\]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:CodeJam.Collections.ArrayExtensions.Any``1(``0[])"\]

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
This method performs fast check instead of creating enumerator

## See Also


#### Reference
<a href="T_CodeJam_Collections_ArrayExtensions">ArrayExtensions Class</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />
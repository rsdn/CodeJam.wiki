# ArrayExtensions.ConvertAll(*TInput*, *TOutput*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Converts an array of one type to an array of another type.

**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[NotNullAttribute]
[PureAttribute]
public static TOutput[] ConvertAll<TInput, TOutput>(
	[NotNullAttribute] this TInput[] array,
	[NotNullAttribute][InstantHandleAttribute] Converter<TInput, TOutput> converter
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
<NotNullAttribute>
<PureAttribute>
Public Shared Function ConvertAll(Of TInput, TOutput) ( 
	<NotNullAttribute> array As TInput(),
	<NotNullAttribute><InstantHandleAttribute> converter As Converter(Of TInput, TOutput)
) As TOutput()
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
[<NotNullAttribute>]
[<PureAttribute>]
static member ConvertAll : 
        [<NotNullAttribute>] array : 'TInput[] * 
        [<NotNullAttribute>][<InstantHandleAttribute>] converter : Converter<'TInput, 'TOutput> -> 'TOutput[] 

```


#### Parameters
&nbsp;<dl><dt>array</dt><dd>Type: *TInput*[]<br />The one-dimensional, zero-based <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> to convert to a target type.</dd><dt>converter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/kt456a2y" target="_blank">System.Converter</a>(*TInput*, *TOutput*)<br />A <a href="http://msdn2.microsoft.com/en-us/library/kt456a2y" target="_blank">Converter(TInput, TOutput)</a> that converts each element from one type to another type.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TInput</dt><dd>The type of the elements of the source array.</dd><dt>TOutput</dt><dd>The type of the elements of the target array.</dd></dl>

#### Return Value
Type: *TOutput*[]<br />An array of the target type containing the converted elements from the source array.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type . When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*array* is null.-or-*converter* is null.</td></tr></table>

## See Also


#### Reference
<a href="T_CodeJam_Collections_ArrayExtensions">ArrayExtensions Class</a><br /><a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />
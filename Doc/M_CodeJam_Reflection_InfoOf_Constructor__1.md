# InfoOf.Constructor(*T*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns the contsructor.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[NotNullAttribute]
[PureAttribute]
public static ConstructorInfo Constructor<T>(
	[NotNullAttribute] Expression<Func<T>> expression
)

```

**VB**<br />
``` VB
<NotNullAttribute>
<PureAttribute>
Public Shared Function Constructor(Of T) ( 
	<NotNullAttribute> expression As Expression(Of Func(Of T))
) As ConstructorInfo
```

**F#**<br />
``` F#
[<NotNullAttribute>]
[<PureAttribute>]
static member Constructor : 
        [<NotNullAttribute>] expression : Expression<Func<'T>> -> ConstructorInfo 

```


#### Parameters
&nbsp;<dl><dt>expression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a>(*T*))<br />The expression to analyze.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b89d2dac" target="_blank">ConstructorInfo</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/b89d2dac" target="_blank">ConstructorInfo</a> instance.

## See Also


#### Reference
<a href="T_CodeJam_Reflection_InfoOf">InfoOf Class</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />
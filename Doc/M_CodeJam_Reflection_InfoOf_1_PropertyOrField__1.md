# InfoOf(*T*).PropertyOrField(*TValue*) Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns the property or field.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[NotNullAttribute]
[PureAttribute]
public static MemberInfo PropertyOrField<TValue>(
	[NotNullAttribute] Expression<Func<T, TValue>> expression
)

```

**VB**<br />
``` VB
<NotNullAttribute>
<PureAttribute>
Public Shared Function PropertyOrField(Of TValue) ( 
	<NotNullAttribute> expression As Expression(Of Func(Of T, TValue))
) As MemberInfo
```

**F#**<br />
``` F#
[<NotNullAttribute>]
[<PureAttribute>]
static member PropertyOrField : 
        [<NotNullAttribute>] expression : Expression<Func<'T, 'TValue>> -> MemberInfo 

```


#### Parameters
&nbsp;<dl><dt>expression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(<a href="T_CodeJam_Reflection_InfoOf_1">*T*</a>, *TValue*))<br />The expression to analyze.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TValue</dt><dd /></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a> instance.

## See Also


#### Reference
<a href="T_CodeJam_Reflection_InfoOf_1">InfoOf(T) Class</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />
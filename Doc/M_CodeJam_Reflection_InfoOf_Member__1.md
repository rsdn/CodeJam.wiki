# InfoOf.Member(*T*) Method (Expression(Func(*T*, Object)))
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns the <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a>.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static MemberInfo Member<T>(
	Expression<Func<T, Object>> expression
)

```

**VB**<br />
``` VB
Public Shared Function Member(Of T) ( 
	expression As Expression(Of Func(Of T, Object))
) As MemberInfo
```

**F#**<br />
``` F#
static member Member : 
        expression : Expression<Func<'T, Object>> -> MemberInfo 

```


#### Parameters
&nbsp;<dl><dt>expression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(*T*, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>))<br />The expression to analyze.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/8fek28hz" target="_blank">MemberInfo</a> instance.

## See Also


#### Reference
<a href="T_CodeJam_Reflection_InfoOf">InfoOf Class</a><br /><a href="Overload_CodeJam_Reflection_InfoOf_Member">Member Overload</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />
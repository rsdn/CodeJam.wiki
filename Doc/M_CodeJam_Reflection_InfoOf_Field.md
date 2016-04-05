# InfoOf.Field Method (Expression(Func(Object)))
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns the field.

**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static FieldInfo Field(
	Expression<Func<Object>> expression
)
```

**VB**<br />
``` VB
Public Shared Function Field ( 
	expression As Expression(Of Func(Of Object))
) As FieldInfo
```

**F#**<br />
``` F#
static member Field : 
        expression : Expression<Func<Object>> -> FieldInfo 

```


#### Parameters
&nbsp;<dl><dt>expression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb335710" target="_blank">System.Linq.Expressions.Expression</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>))<br />The expression to analyze.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/d8c2tewk" target="_blank">FieldInfo</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/d8c2tewk" target="_blank">FieldInfo</a> instance.

## See Also


#### Reference
<a href="T_CodeJam_Reflection_InfoOf">InfoOf Class</a><br /><a href="Overload_CodeJam_Reflection_InfoOf_Field">Field Overload</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />
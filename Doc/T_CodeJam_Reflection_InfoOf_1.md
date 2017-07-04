# InfoOf(*T*) Class
 

Provides a helper class to get the property, field, ctor or method from an expression.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Reflection.InfoOf(T)<br />
**Namespace:**&nbsp;<a href="N_CodeJam_Reflection">CodeJam.Reflection</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static class InfoOf<T>

```

**VB**<br />
``` VB
Public NotInheritable Class InfoOf(Of T)
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type InfoOf<'T> =  class end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "T:CodeJam.Reflection.InfoOf`1"\]</dd></dl>&nbsp;
The InfoOf(T) type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_InfoOf_1_Constructor">Constructor</a></td><td>
Returns the constructor.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_InfoOf_1_Field__1">Field(TValue)</a></td><td>
Returns the field.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_InfoOf_1_Member__1">Member(TValue)</a></td><td>
Returns the property or field.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_InfoOf_1_Method">Method(Expression(Action(T)))</a></td><td>
Returns the method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_InfoOf_1_Method__1">Method(TResult)(Expression(Func(T, TResult)))</a></td><td>
Returns the method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_InfoOf_1_Property__1">Property(TValue)</a></td><td>
Returns the property.</td></tr></table>&nbsp;
<a href="#infoof(*t*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />
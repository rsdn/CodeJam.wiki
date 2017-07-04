# ComparerBuilder(*T*) Class
 

Builds comparer functions and comparers.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Collections.ComparerBuilder(T)<br />
**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static class ComparerBuilder<T>

```

**VB**<br />
``` VB
Public NotInheritable Class ComparerBuilder(Of T)
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type ComparerBuilder<'T> =  class end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of objects to compare.</dd></dl>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_ComparerBuilder_1_GetEqualityComparer">GetEqualityComparer()</a></td><td>
Returns implementations of the <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer(T)</a> generic interface based on object public members equality.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_ComparerBuilder_1_GetEqualityComparer_2">GetEqualityComparer(Expression(Func(T, Object))[])</a></td><td>
Returns implementations of the <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer(T)</a> generic interface based on provided object public members equality.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_ComparerBuilder_1_GetEqualityComparer_1">GetEqualityComparer(Func(TypeAccessor(T), IEnumerable(MemberAccessor)))</a></td><td>
Returns implementations of the <a href="http://msdn2.microsoft.com/en-us/library/ms132151" target="_blank">IEqualityComparer(T)</a> generic interface based on provided object public members equality.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_ComparerBuilder_1_GetEqualsFunc">GetEqualsFunc()</a></td><td>
Returns GetEqualsFunc function for type T to compare.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_ComparerBuilder_1_GetEqualsFunc_2">GetEqualsFunc(Expression(Func(T, Object))[])</a></td><td>
Returns GetEqualsFunc function for provided members for type T to compare.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_ComparerBuilder_1_GetEqualsFunc_1">GetEqualsFunc(IEnumerable(MemberAccessor))</a></td><td>
Returns GetEqualsFunc function for provided members for type T to compare.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_ComparerBuilder_1_GetGetHashCodeFunc">GetGetHashCodeFunc()</a></td><td>
Returns GetHashCode function for type T to compare.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_ComparerBuilder_1_GetGetHashCodeFunc_2">GetGetHashCodeFunc(Expression(Func(T, Object))[])</a></td><td>
Returns GetHashCode function for provided members for type T to compare.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_ComparerBuilder_1_GetGetHashCodeFunc_1">GetGetHashCodeFunc(IEnumerable(MemberAccessor))</a></td><td>
Returns GetHashCode function for provided members for type T to compare.</td></tr></table>&nbsp;
<a href="#comparerbuilder(*t*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />
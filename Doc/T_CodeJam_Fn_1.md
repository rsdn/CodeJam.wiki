# Fn(*T*) Class
 _**\[This is preliminary documentation and is subject to change.\]**_

Helper methods for <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func(TResult)</a>


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Fn(T)<br />
**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PublicAPIAttribute]
public static class Fn<T>

```

**VB**<br />
``` VB
<PublicAPIAttribute>
Public NotInheritable Class Fn(Of T)
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<PublicAPIAttribute>]
type Fn<'T> =  class end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /></dl>&nbsp;
The Fn(T) type exposes the following members.


## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_Fn_1_False">False</a></td><td>
The function that returns false.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_Fn_1_FalsePredicate">FalsePredicate</a></td><td>
The function that always returns false.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_Fn_1_Identity">Identity</a></td><td>
The function that returns the same object which was passed as parameter.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_Fn_1_IdentityConverter">IdentityConverter</a></td><td>
The function that returns the same object which was passed as parameter.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_Fn_1_IsNotNull">IsNotNull</a></td><td>
The function that returns true if an object is not null.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_Fn_1_IsNull">IsNull</a></td><td>
The function that returns true if an object is null.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_Fn_1_True">True</a></td><td>
The function that always returns true.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_Fn_1_TruePredicate">TruePredicate</a></td><td>
The function that returns true.</td></tr></table>&nbsp;
<a href="#fn(*t*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam">CodeJam Namespace</a><br />
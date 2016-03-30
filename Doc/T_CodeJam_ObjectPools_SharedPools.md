# SharedPools Class
 _**\[This is preliminary documentation and is subject to change.\]**_

Shared object pool for roslyn Use this shared pool if only concern is reducing object allocations. if perf of an object pool itself is also a concern, use ObjectPool directly. For example, if you want to create a million of small objects within a second, use the ObjectPool directly. it should have much less overhead than using this.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.ObjectPools.SharedPools<br />
**Namespace:**&nbsp;<a href="N_CodeJam_ObjectPools">CodeJam.ObjectPools</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PublicAPIAttribute]
public static class SharedPools
```

**VB**<br />
``` VB
<PublicAPIAttribute>
Public NotInheritable Class SharedPools
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<PublicAPIAttribute>]
type SharedPools =  class end
```

The SharedPools type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ObjectPools_SharedPools_BigDefault__1">BigDefault(T)</a></td><td>
The pool that uses default constructor with 100 elements pooled</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ObjectPools_SharedPools_Default__1">Default(T)</a></td><td>
The pool that uses default constructor with 20 elements pooled</td></tr></table>&nbsp;
<a href="#sharedpools-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_ObjectPools">CodeJam.ObjectPools Namespace</a><br />
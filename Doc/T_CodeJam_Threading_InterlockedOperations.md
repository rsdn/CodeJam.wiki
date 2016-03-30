# InterlockedOperations Class
 _**\[This is preliminary documentation and is subject to change.\]**_

Provides a helper class for initializing a values in a thread-safe manner.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Threading.InterlockedOperations<br />
**Namespace:**&nbsp;<a href="N_CodeJam_Threading">CodeJam.Threading</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PublicAPIAttribute]
public static class InterlockedOperations
```

**VB**<br />
``` VB
<PublicAPIAttribute>
Public NotInheritable Class InterlockedOperations
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<PublicAPIAttribute>]
type InterlockedOperations =  class end
```


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_InterlockedOperations_Initialize__1">Initialize(T)(T, T)</a></td><td>
Initialize the value referenced by *target* in a thread-safe manner. The value is changed to *value* only if the current value is null.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Threading_InterlockedOperations_Initialize__1_1">Initialize(T)(T, T, T)</a></td><td>
Initialize the value referenced by *target* in a thread-safe manner. The value is changed to *initializedValue* only if the current value is *uninitializedValue*.</td></tr></table>&nbsp;
<a href="#interlockedoperations-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Threading">CodeJam.Threading Namespace</a><br />
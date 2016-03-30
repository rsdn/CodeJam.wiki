# OptionExtensions Class
 _**\[This is preliminary documentation and is subject to change.\]**_

Extensions for <a href="T_CodeJam_Option_1">Option(T)</a>


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.OptionExtensions<br />
**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PublicAPIAttribute]
public static class OptionExtensions
```

**VB**<br />
``` VB
<ExtensionAttribute>
<PublicAPIAttribute>
Public NotInheritable Class OptionExtensions
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<ExtensionAttribute>]
[<PublicAPIAttribute>]
type OptionExtensions =  class end
```

The OptionExtensions type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_OptionExtensions_GetValueOrDefault__1">GetValueOrDefault(T)</a></td><td>
Returns value of *option*, or *defaultValue* if *option* hasn't it.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_OptionExtensions_Map__2">Map(T, TResult)</a></td><td>
Converts *option* value to another option with *selectFunc*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_OptionExtensions_Match__1">Match(T)(Option(T), Action(Option(T)), Action)</a></td><td>
Calls *someAction* if *option* has value, and *noneAction* otherwise.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_OptionExtensions_Match__2">Match(T, TResult)(Option(T), Func(Option(T), TResult), Func(TResult))</a></td><td>
Calls *someFunc* if *option* has value, and *noneFunc* otherwise.</td></tr></table>&nbsp;
<a href="#optionextensions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam">CodeJam Namespace</a><br />
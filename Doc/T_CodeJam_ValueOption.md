# ValueOption Class
 _**\[This is preliminary documentation and is subject to change.\]**_

Methods to work with ValueOption


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.ValueOption<br />
**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static class ValueOption
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public NotInheritable Class ValueOption
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<ExtensionAttribute>]
type ValueOption =  class end
```

The ValueOption type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ValueOption_None__1">None(T)</a></td><td>
Creates instance of ValueOption without value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ValueOption_Some__1">Some(T)</a></td><td>
Creates instance of ValueOption with specified value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ValueOption_SomeHasValue__1">SomeHasValue(T)(Nullable(T))</a></td><td>
Creates instance of ValueOption with specified value, if *value* has value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ValueOption_SomeHasValue__1_1">SomeHasValue(T)(T)</a></td><td>
Creates instance of ValueOption with specified value, if value not null.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ValueOption_With__2">With(T, TResult)(ValueOption(T), Func(T, TResult))</a></td><td>
Converts *option* value to another option with *selectFunc*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ValueOption_With__2_1">With(T, TResult)(ValueOption(T), Func(T, TResult), Func(TResult))</a></td><td>
Converts *option* value to another option with *selectFunc*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_ValueOption_With__2_2">With(T, TResult)(ValueOption(T), Func(T, TResult), TResult)</a></td><td>
Converts *option* value to another option with *selectFunc*.</td></tr></table>&nbsp;
<a href="#valueoption-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam">CodeJam Namespace</a><br />
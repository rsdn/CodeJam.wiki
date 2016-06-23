# Convert(*TFrom*, *TTo*) Class
 _**\[This is preliminary documentation and is subject to change.\]**_

Provides data convertion functionality.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Mapping.Convert(TFrom, TTo)<br />
**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static class Convert<TFrom, TTo>

```

**VB**<br />
``` VB
Public NotInheritable Class Convert(Of TFrom, TTo)
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type Convert<'TFrom, 'TTo> =  class end
```


#### Type Parameters
&nbsp;<dl><dt>TFrom</dt><dd>Type to convert from.</dd><dt>TTo</dt><dd>Type to convert to.</dd></dl>&nbsp;
The Convert(TFrom, TTo) type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_Mapping_Convert_2_Expression">Expression</a></td><td>
Represents an expression that converts a value of <i>TFrom</i> type to <i>TTo</i> type.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_Mapping_Convert_2_From">From</a></td><td>
Returns a function that converts a value of <i>TFrom</i> type to <i>TTo</i> type.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_Mapping_Convert_2_Lambda">Lambda</a></td><td>
Represents a function that converts a value of <i>TFrom</i> type to <i>TTo</i> type.</td></tr></table>&nbsp;
<a href="#convert(*tfrom*,-*tto*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />
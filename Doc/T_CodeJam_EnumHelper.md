# EnumHelper Class
 

Extension methods for Enum types


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.EnumHelper<br />
**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public static class EnumHelper
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public NotInheritable Class EnumHelper
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<ExtensionAttribute>]
type EnumHelper =  class end
```

The EnumHelper type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_EnumHelper_AreFlagsDefined__1">AreFlagsDefined(TEnum)</a></td><td>
Determines whether all bits of the flags combination are defined.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_EnumHelper_ClearFlag__1">ClearFlag(TEnum)</a></td><td>
Clears the flag.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_EnumHelper_GetDescription__1">GetDescription(TEnum)</a></td><td>
Returns description of enum value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_EnumHelper_GetDisplayName__1">GetDisplayName(TEnum)</a></td><td>
Returns description of enum value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_EnumHelper_GetEnumValue__1">GetEnumValue(TEnum)</a></td><td>
Gets metadata about enum value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_EnumHelper_GetEnumValues">GetEnumValues(Type)</a></td><td>
Returns enum values collection that contains information about enum type and its values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_EnumHelper_GetEnumValues__1">GetEnumValues(TEnum)()</a></td><td>
Gets enum values collection that contains information about enum type and its values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_EnumHelper_GetField__1">GetField(TEnum)</a></td><td>
Gets field info of enum value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_EnumHelper_GetFlagsMask__1">GetFlagsMask(TEnum)</a></td><td>
Returns a combination of all flags declared in the enum.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_EnumHelper_GetName__1">GetName(TEnum)</a></td><td>
Returns name of the enum value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_EnumHelper_GetNames__1">GetNames(TEnum)</a></td><td>
Retrieves an array of the names of the constants in a specified enumeration.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_EnumHelper_GetNameValues__1">GetNameValues(TEnum)</a></td><td>
Returns a dictionary containing the enum names and their values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_EnumHelper_GetValues__1">GetValues(TEnum)</a></td><td>
Retrieves an array of the values of the constants in a specified enumeration.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_EnumHelper_IsAnyFlagSet__1">IsAnyFlagSet(TEnum)</a></td><td>
Determines whether any bit from specified flag is set.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_EnumHelper_IsAnyFlagUnset__1">IsAnyFlagUnset(TEnum)</a></td><td>
Determines whether any bit from specified flag is not set.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_EnumHelper_IsDefined__1">IsDefined(TEnum)(String)</a></td><td>
Determines whether the string representation of value is defined.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_EnumHelper_IsDefined__1_1">IsDefined(TEnum)(TEnum)</a></td><td>
Determines whether the specified value is defined.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_EnumHelper_IsFlagsEnum__1">IsFlagsEnum(TEnum)</a></td><td>
Determines whether the enum has flags modifier.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_EnumHelper_IsFlagSet__1">IsFlagSet(TEnum)</a></td><td>
Determines whether the specified flag is set.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_EnumHelper_IsFlagUnset__1">IsFlagUnset(TEnum)</a></td><td>
Determines whether the specified flag is not set.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_EnumHelper_Parse__1">Parse(TEnum)</a></td><td>
Parse the enum value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_EnumHelper_SetFlag__1">SetFlag(TEnum)(TEnum, TEnum)</a></td><td>
Sets the flag.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_EnumHelper_SetFlag__1_1">SetFlag(TEnum)(TEnum, TEnum, Boolean)</a></td><td>
Sets or clears the flag depending on *enabled* value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_EnumHelper_TryParse__1">TryParse(TEnum)(String, Boolean)</a></td><td>
Try to parse the enum value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_EnumHelper_TryParse__1_2">TryParse(TEnum)(String, TEnum)</a></td><td>
Try to parse the enum value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_EnumHelper_TryParse__1_1">TryParse(TEnum)(String, Boolean, TEnum)</a></td><td>
Try to parse the enum value.</td></tr></table>&nbsp;
<a href="#enumhelper-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam">CodeJam Namespace</a><br />
# Range Class
 

Helper methods for the .

Helper methods for the .

Helper methods for the .


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Ranges.Range<br />
**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static class Range
```

**VB**<br />
``` VB
Public NotInheritable Class Range
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type Range =  class end
```

The Range type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_BoundaryFrom__1">BoundaryFrom(T)</a></td><td>
Inclusive boundary From factory method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_BoundaryFromExclusive__1">BoundaryFromExclusive(T)</a></td><td>
Exclusive boundary From factory method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_BoundaryFromInfinity__1">BoundaryFromInfinity(T)</a></td><td>
Negative infinity boundary (-∞) factory method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_BoundaryTo__1">BoundaryTo(T)</a></td><td>
Inclusive boundary To factory method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_BoundaryToExclusive__1">BoundaryToExclusive(T)</a></td><td>
Exclusive boundary To factory method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_BoundaryToInfinity__1">BoundaryToInfinity(T)</a></td><td>
Positive infinity boundary (+∞) factory method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_Create__1_1">Create(T)(T, T)</a></td><td>
Creates the range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_Create__1">Create(T)(RangeBoundaryFrom(T), RangeBoundaryTo(T))</a></td><td>
Creates the range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_Create__2_1">Create(T, TKey)(T, T, TKey)</a></td><td>
Creates the range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_Create__2">Create(T, TKey)(RangeBoundaryFrom(T), RangeBoundaryTo(T), TKey)</a></td><td>
Creates the range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_CreateExclusive__1">CreateExclusive(T)(T, T)</a></td><td>
Creates the range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_CreateExclusive__2">CreateExclusive(T, TKey)(T, T, TKey)</a></td><td>
Creates the range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_CreateExclusiveFrom__1">CreateExclusiveFrom(T)(T, T)</a></td><td>
Creates the range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_CreateExclusiveFrom__2">CreateExclusiveFrom(T, TKey)(T, T, TKey)</a></td><td>
Creates the range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_CreateExclusiveTo__1">CreateExclusiveTo(T)(T, T)</a></td><td>
Creates the range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_CreateExclusiveTo__2">CreateExclusiveTo(T, TKey)(T, T, TKey)</a></td><td>
Creates the range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_IsValid__1_1">IsValid(T)(T, T)</a></td><td>
Returns true if the boundaries can be used for valid range creation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_IsValid__1">IsValid(T)(RangeBoundaryFrom(T), RangeBoundaryTo(T))</a></td><td>
Returns true if the boundaries can be used for valid range creation.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_Max__1">Max(T)(RangeBoundaryFrom(T), RangeBoundaryFrom(T))</a></td><td>
Returns the greater one of the two boundaries.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_Max__1_1">Max(T)(RangeBoundaryTo(T), RangeBoundaryTo(T))</a></td><td>
Returns the greater one of the two boundaries.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_MaxFrom__1">MaxFrom(T)</a></td><td>
Returns the greater one of the two From boundaries.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_MaxTo__1">MaxTo(T)</a></td><td>
Returns the greater one of the two To boundaries.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_Min__1">Min(T)(RangeBoundaryFrom(T), RangeBoundaryFrom(T))</a></td><td>
Returns the less one of the two boundaries.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_Min__1_1">Min(T)(RangeBoundaryTo(T), RangeBoundaryTo(T))</a></td><td>
Returns the less one of the two boundaries.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_MinFrom__1">MinFrom(T)</a></td><td>
Returns the less one of the two From boundaries.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_MinTo__1">MinTo(T)</a></td><td>
Returns the less one of the two To boundaries.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_TryCreate__1_1">TryCreate(T)(T, T)</a></td><td>
Tries to create the range. Returns empty range if failed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_TryCreate__1">TryCreate(T)(RangeBoundaryFrom(T), RangeBoundaryTo(T))</a></td><td>
Tries to create the range. Returns empty range if failed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_TryCreate__2_1">TryCreate(T, TKey)(T, T, TKey)</a></td><td>
Tries to create the range. Returns empty range if failed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_TryCreate__2">TryCreate(T, TKey)(RangeBoundaryFrom(T), RangeBoundaryTo(T), TKey)</a></td><td>
Tries to create the range. Returns empty range if failed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_TryCreateExclusive__1">TryCreateExclusive(T)(T, T)</a></td><td>
Tries to create the range. Returnss empty range if failed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_TryCreateExclusive__2">TryCreateExclusive(T, TKey)(T, T, TKey)</a></td><td>
Tries to create the range. Returnss empty range if failed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_TryCreateExclusiveFrom__1">TryCreateExclusiveFrom(T)(T, T)</a></td><td>
Tries to create the range. Returns empty range if failed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_TryCreateExclusiveFrom__2">TryCreateExclusiveFrom(T, TKey)(T, T, TKey)</a></td><td>
Tries to create the range. Returns empty range if failed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_TryCreateExclusiveTo__1">TryCreateExclusiveTo(T)(T, T)</a></td><td>
Tries to create the range. Returns empty range if failed.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_Range_TryCreateExclusiveTo__2">TryCreateExclusiveTo(T, TKey)(T, T, TKey)</a></td><td>
Tries to create the range. Returns empty range if failed.</td></tr></table>&nbsp;
<a href="#range-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br /><a href="T_CodeJam_Ranges_Range_1">CodeJam.Ranges.Range(T)</a><br /><a href="T_CodeJam_Ranges_Range_1">CodeJam.Ranges.Range(T)</a><br /><a href="T_CodeJam_Ranges_Range_1">CodeJam.Ranges.Range(T)</a><br />
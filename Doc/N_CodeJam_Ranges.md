# CodeJam.Ranges Namespace
 

The CodeJam.Ranges namespace contains types for operations over ranges of values.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Ranges_CompositeRange">CompositeRange</a></td><td>
Helper methods for the .</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Ranges_CompositeRangeExtensions">CompositeRangeExtensions</a></td><td>
Extension methods for <a href="T_CodeJam_Ranges_CompositeRange_1">CompositeRange(T)</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Ranges_Range">Range</a></td><td>
Helper methods for the .</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_Ranges_RangeExtensions">RangeExtensions</a></td><td>
Extension methods for <a href="T_CodeJam_Ranges_Range_1">Range(T)</a>.</td></tr></table>

## Structures
&nbsp;<table><tr><th></th><th>Structure</th><th>Description</th></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_CodeJam_Ranges_CompositeRange_1">CompositeRange(T)</a></td><td>
Describes a composite range that contains some subranges.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_CodeJam_Ranges_CompositeRange_2">CompositeRange(T, TKey)</a></td><td>
Describes a range of the values.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_CodeJam_Ranges_Range_1">Range(T)</a></td><td>
Describes a range of the values.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_CodeJam_Ranges_Range_2">Range(T, TKey)</a></td><td>
Describes a range of the values with a key attached.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">RangeBoundaryFrom(T)</a></td><td>
The From boundary of the range.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_CodeJam_Ranges_RangeBoundaryTo_1">RangeBoundaryTo(T)</a></td><td>
The To boundary of the range.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_CodeJam_Ranges_RangeIntersection_1">RangeIntersection(T)</a></td><td>
Describes an intersection of multiple ranges.</td></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_CodeJam_Ranges_RangeIntersection_2">RangeIntersection(T, TKey)</a></td><td>
Describes an intersection of multiple ranges.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_CodeJam_Ranges_ICompositeRange_1">ICompositeRange(T)</a></td><td>
Common interface for different composite range implementations</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_CodeJam_Ranges_IRange_1">IRange(T)</a></td><td>
Common interface for different range implementations</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_CodeJam_Ranges_IRangeFactory_2">IRangeFactory(T, TRange)</a></td><td>
Common factory interface to enable 'derived' range creation. Use case example: preserve the key of the range on range intersection.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_CodeJam_Ranges_RangeBoundaryFromKind">RangeBoundaryFromKind</a></td><td>
The kind of From range boundary.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_CodeJam_Ranges_RangeBoundaryToKind">RangeBoundaryToKind</a></td><td>
The kind of To range boundary.</td></tr></table>

## Examples
TBD.
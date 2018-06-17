# CompositeRangeExtensions Class
 

Extension methods for <a href="T_CodeJam_Ranges_CompositeRange_1">CompositeRange(T)</a>.

Extension methods for .

Extension methods for .


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Ranges.CompositeRangeExtensions<br />
**Namespace:**&nbsp;<a href="N_CodeJam_Ranges">CodeJam.Ranges</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public static class CompositeRangeExtensions
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public NotInheritable Class CompositeRangeExtensions
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<ExtensionAttribute>]
type CompositeRangeExtensions =  class end
```


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_GetComplementation__1">GetComplementation(T)(Range(T))</a></td><td>
Returns complementation composite range. Result range contains result of (infinityRange.Exclude(*range*).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_GetComplementation__2">GetComplementation(T, TKey)(Range(T, TKey))</a></td><td>
Returns complementation composite range. Result range contains result of (infinityRange.Exclude(*range*).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_ToCompositeRange__1">ToCompositeRange(T)(Range(T))</a></td><td>
Converts range to the composite range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_ToCompositeRange__1_1">ToCompositeRange(T)(IEnumerable(Range(T)))</a></td><td>
Converts sequence of elements to the composite range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_ToCompositeRange__2">ToCompositeRange(T, TKey)(Range(T, TKey))</a></td><td>
Converts range to the composite range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_ToCompositeRange__2_1">ToCompositeRange(T, TKey)(IEnumerable(Range(T, TKey)))</a></td><td>
Converts sequence of elements to the composite range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_ToCompositeRange__2_2">ToCompositeRange(T, TKey)(IEnumerable(TKey), Func(TKey, T), Func(TKey, T))</a></td><td>
Converts sequence of elements to the composite range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_ToCompositeRange__3">ToCompositeRange(TSource, T, TKey)(IEnumerable(TSource), Func(TSource, T), Func(TSource, T), Func(TSource, TKey))</a></td><td>
Converts sequence of elements to the composite range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_ToCompositeRangeFrom__2">ToCompositeRangeFrom(TSource, T)(IEnumerable(TSource), Func(TSource, T))</a></td><td>
Converts sequence of elements to the composite range using only From boundary. The To boundary value is taken from the next item in sequence (+∞ for the last item in sequence)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_ToCompositeRangeFrom__3">ToCompositeRangeFrom(TSource, T, TKey)(IEnumerable(TSource), Func(TSource, T), Func(TSource, TKey))</a></td><td>
Converts sequence of elements to the composite range using only From boundary. The To boundary value is taken from the next item in sequence (+∞ for the last item in sequence)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_ToCompositeRangeTo__2">ToCompositeRangeTo(TSource, T)(IEnumerable(TSource), Func(TSource, T))</a></td><td>
Converts sequence of elements to the composite range using only To boundary. The From boundary value is taken from the previous item in sequence (-∞ for the last item in sequence).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_CompositeRangeExtensions_ToCompositeRangeTo__3">ToCompositeRangeTo(TSource, T, TKey)(IEnumerable(TSource), Func(TSource, T), Func(TSource, TKey))</a></td><td>
Converts sequence of elements to the composite range using only To boundary. The From boundary value is taken from the previous item in sequence (-∞ for the last item in sequence).</td></tr></table>&nbsp;
<a href="#compositerangeextensions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br /><a href="T_CodeJam_Ranges_CompositeRange_1">CodeJam.Ranges.CompositeRange(T)</a><br /><a href="T_CodeJam_Ranges_CompositeRange_1">CodeJam.Ranges.CompositeRange(T)</a><br />
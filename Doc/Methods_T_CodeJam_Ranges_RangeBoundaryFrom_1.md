# RangeBoundaryFrom(*T*) Methods
 

The <a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">RangeBoundaryFrom(T)</a> generic type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_AdjustAndCreate">AdjustAndCreate</a></td><td>
Infrastructure helper method to create a boundary that handles default and infinite values. The boundaryKind should be either Inclusive or Exclusive</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_CompareTo_2">CompareTo(T)</a></td><td>
Compares the current boundary with the value of another From boundary. Following order is used: '∅' < '-∞' < 'a)' < '[a' == 'a]' < '(a' < '+∞'.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_CompareTo">CompareTo(RangeBoundaryFrom(T))</a></td><td>
Compares the current boundary with another one. Following order is used: '∅' < '-∞' < 'a)' < '[a' == 'a]' < '(a' < '+∞'.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_CompareTo_1">CompareTo(RangeBoundaryTo(T))</a></td><td>
Compares the current boundary with another one. Following order is used: '∅' < '-∞' < 'a)' < '[a' == 'a]' < '(a' < '+∞'.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_Equals_1">Equals(Object)</a></td><td>
Indicates whether the current boundary and a specified object are equal.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">ValueType.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_Equals">Equals(RangeBoundaryFrom(T))</a></td><td>
Indicates whether the current boundary is equal to another.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_GetComplementation">GetComplementation</a></td><td>
Returns complementation for the boundary. The conversions are: * 'a]' -> '(a' * '[a' -> 'a)' * 'a)' -> '[a' * '(a' -> 'a]' Empty or infinite boundaries will throw. Check the <a href="P_CodeJam_Ranges_RangeBoundaryFrom_1_HasValue">HasValue</a> before calling the method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_GetHashCode">GetHashCode</a></td><td>
Returns the hash code for the current boundary.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">ValueType.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_GetValueOrDefault">GetValueOrDefault()</a></td><td>
The value of the boundary or the default(T) if <a href="P_CodeJam_Ranges_RangeBoundaryFrom_1_HasValue">HasValue</a> property equals to `false`.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_GetValueOrDefault_1">GetValueOrDefault(T)</a></td><td>
The value of the boundary or the *defaultValue* if <a href="P_CodeJam_Ranges_RangeBoundaryFrom_1_HasValue">HasValue</a> property equals to `false`.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_IsComplementationFor">IsComplementationFor</a></td><td>
Checks that the boundary is complementation for specified boundary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_IsValid">IsValid</a></td><td>
Infrastructure helper method to check if the value can be used as the value of the boundary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_ToExclusive">ToExclusive</a></td><td>
Creates a new boundary with exclusive boundary kind if the current boundary has a value. The original boundary is returned otherwise.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_ToInclusive">ToInclusive</a></td><td>
Creates a new boundary with inclusive boundary kind if the current boundary has a value. The original boundary is returned otherwise.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_ToString">ToString()</a></td><td>
Returns string representation of the boundary.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ValueType.ToString()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_ToString_1">ToString(String)</a></td><td>
Returns string representation of the boundary using the specified format string. If *T* does not implement  the format string is ignored</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_ToString_2">ToString(String, IFormatProvider)</a></td><td>
Returns string representation of the boundary using the specified format string. If *T* does not implement  the format string is ignored</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_WithValue">WithValue(Func(T, T))</a></td><td>
Creates a new boundary with updated value (if the current boundary has one). If the boundary has no value the method returns the boundary unchanged.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Ranges_RangeBoundaryFrom_1_WithValue__1">WithValue(T2)(Func(T, T2))</a></td><td>
Creates a new boundary with updated value (if the current boundary has one). If the boundary has no value the method returns the boundary unchanged.</td></tr></table>&nbsp;
<a href="#rangeboundaryfrom(*t*)-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_CodeJam_Ranges_RangeBoundaryFrom_1">RangeBoundaryFrom(T) Structure</a><br /><a href="N_CodeJam_Ranges">CodeJam.Ranges Namespace</a><br />
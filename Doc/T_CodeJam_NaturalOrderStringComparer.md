# NaturalOrderStringComparer Class
 _**\[This is preliminary documentation and is subject to change.\]**_

String comparisons using a "natural order" algorithm.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.NaturalOrderStringComparer<br />
**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[PublicAPIAttribute]
public class NaturalOrderStringComparer : IComparer<string>
```

**VB**<br />
``` VB
<PublicAPIAttribute>
Public Class NaturalOrderStringComparer
	Implements IComparer(Of String)
```

**F#**<br />
``` F#
[<PublicAPIAttribute>]
type NaturalOrderStringComparer =  
    class
        interface IComparer<string>
    end
```

The NaturalOrderStringComparer type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_NaturalOrderStringComparer_Comparer">Comparer</a></td><td>
Gets a NaturalOrderStringComparer object that performs a string comparison using a "natural order" algorithm.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_NaturalOrderStringComparer_Comparision">Comparision</a></td><td>
Gets a <a href="http://msdn2.microsoft.com/en-us/library/tfakywbh" target="_blank">Comparison(T)</a> delegate that performs a string comparison using a "natural order" algorithm.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_NaturalOrderStringComparer_IgnoreCaseComparer">IgnoreCaseComparer</a></td><td>
Gets a NaturalOrderStringComparer object that performs a case-insensitive string comparison using a "natural order" algorithm.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_CodeJam_NaturalOrderStringComparer_IgnoreCaseComparision">IgnoreCaseComparision</a></td><td>
Gets a <a href="http://msdn2.microsoft.com/en-us/library/tfakywbh" target="_blank">Comparison(T)</a> delegate that performs a case-insensitive string comparison using a "natural order" algorithm.</td></tr></table>&nbsp;
<a href="#naturalorderstringcomparer-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_NaturalOrderStringComparer_Compare">Compare(String, String)</a></td><td>
Compares two objects and returns a value indicating whether one is less than, equal to, or greater than the other.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_NaturalOrderStringComparer_Compare_1">Compare(String, String, Boolean)</a></td><td>
Compares two objects and returns a value indicating whether one is less than, equal to, or greater than the other.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#naturalorderstringcomparer-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam">CodeJam Namespace</a><br />
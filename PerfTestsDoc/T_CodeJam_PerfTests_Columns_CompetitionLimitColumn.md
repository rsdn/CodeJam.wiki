# CompetitionLimitColumn Class
 

Displays metric (upper or lower boundary) for the benchmark to baseline comparison.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.PerfTests.Columns.CompetitionLimitColumn<br />
**Namespace:**&nbsp;<a href="N_CodeJam_PerfTests_Columns">CodeJam.PerfTests.Columns</a><br />**Assembly:**&nbsp;CodeJam.PerfTests (in CodeJam.PerfTests.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public class CompetitionLimitColumn : IColumn
```

**VB**<br />
``` VB
Public Class CompetitionLimitColumn
	Implements IColumn
```

**F#**<br />
``` F#
type CompetitionLimitColumn =  
    class
        interface IColumn
    end
```

<br />
The CompetitionLimitColumn type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Columns_CompetitionLimitColumn__ctor">CompetitionLimitColumn</a></td><td>
Initializes a new instance of the CompetitionLimitColumn class.</td></tr></table>&nbsp;
<a href="#competitionlimitcolumn-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Columns_CompetitionLimitColumn_AlwaysShow">AlwaysShow</a></td><td>
Should be shown anyway.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Columns_CompetitionLimitColumn_Category">Category</a></td><td>
Category of the column.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Columns_CompetitionLimitColumn_ColumnName">ColumnName</a></td><td>
The name of the column.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Columns_CompetitionLimitColumn_CompetitionLimitProvider">CompetitionLimitProvider</a></td><td>
Instance of competition limit provider.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_CodeJam_PerfTests_Columns_CompetitionLimitColumn_UseMaxRatio">UseMaxRatio</a></td><td>
Use maximum timing ratio relative to the baseline. if set to `false` the minimum one used.</td></tr></table>&nbsp;
<a href="#competitionlimitcolumn-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Columns_CompetitionLimitColumn_GetValue">GetValue</a></td><td>
Returns value for the column.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Columns_CompetitionLimitColumn_IsAvailable">IsAvailable</a></td><td>
Can provide values for the specified summary.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_PerfTests_Columns_CompetitionLimitColumn_ToString">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> that represents this instance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#competitionlimitcolumn-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_PerfTests_Columns">CodeJam.PerfTests.Columns Namespace</a><br />IColumn<br />
# Mapper(*TFrom*, *TTo*) Class
 _**\[This is preliminary documentation and is subject to change.\]**_

Maps an object of <i>TFrom</i> type to an object of <i>TTo</i> type.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Mapping.Mapper(TFrom, TTo)<br />
**Namespace:**&nbsp;<a href="N_CodeJam_Mapping">CodeJam.Mapping</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public class Mapper<TFrom, TTo>

```

**VB**<br />
``` VB
Public Class Mapper(Of TFrom, TTo)
```

**F#**<br />
``` F#
type Mapper<'TFrom, 'TTo> =  class end
```


#### Type Parameters
&nbsp;<dl><dt>TFrom</dt><dd>Type to map from.</dd><dt>TTo</dt><dd>Type to map to.</dd></dl>&nbsp;
The Mapper(TFrom, TTo) type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_Mapper_2_GetMapper">GetMapper</a></td><td>
Returns a mapper to map an object of <i>TFrom</i> type to an object of <i>TTo</i> type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_Mapper_2_GetMapperEx">GetMapperEx</a></td><td>
Returns a mapper to map an object of <i>TFrom</i> type to an object of <i>TTo</i> type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_Mapper_2_GetMapperExpression">GetMapperExpression</a></td><td>
Returns a mapper expression to map an object of <i>TFrom</i> type to an object of <i>TTo</i> type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_Mapper_2_GetMapperExpressionEx">GetMapperExpressionEx</a></td><td>
Returns a mapper expression to map an object of <i>TFrom</i> type to an object of <i>TTo</i> type. Returned expression is compatible to IQueriable.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_Mapper_2_Map">Map(TFrom)</a></td><td>
Returns a mapper to map an object of <i>TFrom</i> type to an object of <i>TTo</i> type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_Mapper_2_Map_1">Map(TFrom, TTo)</a></td><td>
Returns a mapper to map an object of <i>TFrom</i> type to an object of <i>TTo</i> type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Mapping_Mapper_2_Map_2">Map(TFrom, TTo, IDictionary(Object, Object))</a></td><td>
Returns a mapper to map an object of <i>TFrom</i> type to an object of <i>TTo</i> type.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#mapper(*tfrom*,-*tto*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Mapping">CodeJam.Mapping Namespace</a><br />
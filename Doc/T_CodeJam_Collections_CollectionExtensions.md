# CollectionExtensions Class
 

Various collections extensions.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Collections.CollectionExtensions<br />
**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 2.1.0.0

## Syntax

**C#**<br />
``` C#
public static class CollectionExtensions
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public NotInheritable Class CollectionExtensions
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<ExtensionAttribute>]
type CollectionExtensions =  class end
```


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_CollectionExtensions_AddRange__1">AddRange(T)(ICollection(T), IEnumerable(T))</a></td><td>
Adds the elements to the end of the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_CollectionExtensions_AddRange__1_1">AddRange(T)(ICollection(T), IList(T))</a></td><td>
Adds the elements to the end of the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_CollectionExtensions_AddRange__1_2">AddRange(T)(ICollection(T), T[])</a></td><td>
Adds the elements to the end of the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_CollectionExtensions_DefaultIfEmpty__1">DefaultIfEmpty(T)(List(T), T)</a></td><td>
Returns a new collection with default value if the collection is empty.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_CollectionExtensions_DefaultIfEmpty__1_1">DefaultIfEmpty(T)(T[], T)</a></td><td>
Returns a new array with default value if the array is empty.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_CollectionExtensions_DefaultIfEmpty__2">DefaultIfEmpty(TKey, TValue)(Dictionary(TKey, TValue), TKey, TValue)</a></td><td>
Returns a new dictionary with default value if the dictionary is empty.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_CollectionExtensions_DefaultIfEmpty__2_1">DefaultIfEmpty(TKey, TValue)(Dictionary(TKey, TValue), TKey, TValue, IEqualityComparer(TKey))</a></td><td>
Returns a new dictionary with default value if the dictionary is empty.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_CollectionExtensions_EmptyIfNull__1">EmptyIfNull(T)(IEnumerable(T))</a></td><td>
Returns an empty instance of the collection for null values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_CollectionExtensions_EmptyIfNull__1_1">EmptyIfNull(T)(List(T))</a></td><td>
Returns an empty instance of the collection for null values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_CollectionExtensions_EmptyIfNull__1_2">EmptyIfNull(T)(T[])</a></td><td>
Returns an empty instance of the array for null values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_CollectionExtensions_EmptyIfNull__2">EmptyIfNull(TKey, TValue)(Dictionary(TKey, TValue))</a></td><td>
Returns an empty instance of the dictionary for null values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_CollectionExtensions_EmptyIfNull__2_1">EmptyIfNull(TKey, TValue)(Dictionary(TKey, TValue), IEqualityComparer(TKey))</a></td><td>
Returns an empty instance of the dictionary for null values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_CollectionExtensions_IsNullOrEmpty__1">IsNullOrEmpty(T)(ICollection(T))</a></td><td>
Indicates whether the specified collection is `null` or empty.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_CollectionExtensions_IsNullOrEmpty__1_1">IsNullOrEmpty(T)(T[])</a></td><td>
Indicates whether the specified array is `null` or empty.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_CollectionExtensions_NotNullNorEmpty__1">NotNullNorEmpty(T)(ICollection(T))</a></td><td>
Indicates whether the specified collection is not null nor empty.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_CollectionExtensions_NotNullNorEmpty__1_1">NotNullNorEmpty(T)(T[])</a></td><td>
Indicates whether the specified array is is not null nor empty.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_CollectionExtensions_NullIfEmpty__1">NullIfEmpty(T)(List(T))</a></td><td>
Returns `null` if the collection is empty.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_CollectionExtensions_NullIfEmpty__1_1">NullIfEmpty(T)(T[])</a></td><td>
Returns `null` if the collection is array.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_CollectionExtensions_NullIfEmpty__2">NullIfEmpty(TKey, TValue)(Dictionary(TKey, TValue))</a></td><td>
Returns `null` if the dictionary is empty.</td></tr></table>&nbsp;
<a href="#collectionextensions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />
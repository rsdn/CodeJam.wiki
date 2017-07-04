# ReflectionExtensions.TryGetMetadataAttribute Method 
 


## Overload List
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_TryGetMetadataAttribute__1">TryGetMetadataAttribute(TAttribute)(ICustomAttributeProvider)</a></td><td>
Performs search for metadata attribute. The search is performed in the following order * member attributes, base implementation attributes (if the *attributeProvider* is member of the type) * type attributes, base type attributes (if the *attributeProvider* is type or member of the type) * container type attributes (if the type is nested type) * assembly attributes.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Reflection_ReflectionExtensions_TryGetMetadataAttribute__1_1">TryGetMetadataAttribute(TAttribute)(ICustomAttributeProvider, Boolean)</a></td><td>
Performs search for metadata attribute. If the *thisLevelOnly* is `true`, the search is performed in the following order: * member attributes, base implementation attributes (if the *attributeProvider* is member of the type) * type attributes, base type attributes (if the *attributeProvider* is type or member of the type) * container type attributes (if the type is nested type) * assembly attributes.</td></tr></table>&nbsp;
<a href="#reflectionextensions.trygetmetadataattribute-method">Back to Top</a>

## See Also


#### Reference
<a href="T_CodeJam_Reflection_ReflectionExtensions">ReflectionExtensions Class</a><br /><a href="N_CodeJam_Reflection">CodeJam.Reflection Namespace</a><br />
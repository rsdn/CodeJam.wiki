# SuffixTree Class
 

Implementation of the suffix tree with Ukkonen's algorithm 

## Remarks
See http://stackoverflow.com/questions/9452701/ukkonens-suffix-tree-algorithm-in-plain-english/9513423 and http://www.cise.ufl.edu/~sahni/dsaaj/enrich/c16/suffix.htm


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_CodeJam_Collections_SuffixTreeBase">CodeJam.Collections.SuffixTreeBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;CodeJam.Collections.SuffixTree<br />
**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public class SuffixTree : SuffixTreeBase
```

**VB**<br />
``` VB
Public Class SuffixTree
	Inherits SuffixTreeBase
```

**F#**<br />
``` F#
type SuffixTree =  
    class
        inherit SuffixTreeBase
    end
```

The SuffixTree type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Collections_SuffixTree__ctor">SuffixTree</a></td><td>
Creates instance of SuffixTree.</td></tr></table>&nbsp;
<a href="#suffixtree-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_CodeJam_Collections_SuffixTreeBase_EdgeComparer">EdgeComparer</a></td><td>
The comparer to compare edges of a node against a char
 (Inherited from <a href="T_CodeJam_Collections_SuffixTreeBase">SuffixTreeBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_CodeJam_Collections_SuffixTreeBase_InternalData">InternalData</a></td><td>
Concatenated input strings
 (Inherited from <a href="T_CodeJam_Collections_SuffixTreeBase">SuffixTreeBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_CodeJam_Collections_SuffixTreeBase_NodesCount">NodesCount</a></td><td>
Number of nodes
 (Inherited from <a href="T_CodeJam_Collections_SuffixTreeBase">SuffixTreeBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_CodeJam_Collections_SuffixTreeBase_Root">Root</a></td><td>
The root node
 (Inherited from <a href="T_CodeJam_Collections_SuffixTreeBase">SuffixTreeBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_CodeJam_Collections_SuffixTreeBase_StringLocations">StringLocations</a></td><td>
List of locatons of added strings inside the InternalData
 (Inherited from <a href="T_CodeJam_Collections_SuffixTreeBase">SuffixTreeBase</a>.)</td></tr></table>&nbsp;
<a href="#suffixtree-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Collections_SuffixTreeBase_Add">Add</a></td><td>
Adds a new string to the tree
 (Inherited from <a href="T_CodeJam_Collections_SuffixTreeBase">SuffixTreeBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_Collections_SuffixTreeBase_AddNode">AddNode</a></td><td>
Adds a new node
 (Inherited from <a href="T_CodeJam_Collections_SuffixTreeBase">SuffixTreeBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Collections_SuffixTreeBase_All">All</a></td><td>
Enumerates all suffixes in the suffix tree
 (Inherited from <a href="T_CodeJam_Collections_SuffixTreeBase">SuffixTreeBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_Collections_SuffixTree_AppendNodeText">AppendNodeText</a></td><td>
Appends specified node text.
 (Overrides <a href="M_CodeJam_Collections_SuffixTreeBase_AppendNodeText">SuffixTreeBase.AppendNodeText(StringBuilder, Int32)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_Collections_SuffixTree_BuildFor">BuildFor</a></td><td>
Appends suffixes for the last added string
 (Overrides <a href="M_CodeJam_Collections_SuffixTreeBase_BuildFor">SuffixTreeBase.BuildFor(Int32, Int32)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Collections_SuffixTree_Compact">Compact</a></td><td>
Releases internal structures used only for tree building to free some memory</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Collections_SuffixTreeBase_Contains">Contains</a></td><td>
Checks wether the suffix tree contains the given substring or not
 (Inherited from <a href="T_CodeJam_Collections_SuffixTreeBase">SuffixTreeBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Collections_SuffixTreeBase_ContainsSuffix">ContainsSuffix</a></td><td>
Checks wether the suffix tree contains the given suffix or not
 (Inherited from <a href="T_CodeJam_Collections_SuffixTreeBase">SuffixTreeBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_Collections_SuffixTreeBase_GetNode">GetNode</a></td><td>
Gets a node at the index
 (Inherited from <a href="T_CodeJam_Collections_SuffixTreeBase">SuffixTreeBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Collections_SuffixTreeBase_Print">Print</a></td><td>
Prints the tree structure to the string for the debugging purposes
 (Inherited from <a href="T_CodeJam_Collections_SuffixTreeBase">SuffixTreeBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_CodeJam_Collections_SuffixTreeBase_StartingWith">StartingWith</a></td><td>
Enumerates all suffixes starting with the given prefix
 (Inherited from <a href="T_CodeJam_Collections_SuffixTreeBase">SuffixTreeBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_CodeJam_Collections_SuffixTreeBase_UpdateNode">UpdateNode</a></td><td>
Updates the node at the index
 (Inherited from <a href="T_CodeJam_Collections_SuffixTreeBase">SuffixTreeBase</a>.)</td></tr></table>&nbsp;
<a href="#suffixtree-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected field](media/protfield.gif "Protected field")![Static member](media/static.gif "Static member")</td><td><a href="F_CodeJam_Collections_SuffixTree_InvalidNodeIndex">InvalidNodeIndex</a></td><td>
Unassigned node index</td></tr></table>&nbsp;
<a href="#suffixtree-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />
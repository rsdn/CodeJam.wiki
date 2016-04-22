# XNodeExtensions Class
 _**\[This is preliminary documentation and is subject to change.\]**_

Extensions for XLinq.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Xml.XNodeExtensions<br />
**Namespace:**&nbsp;<a href="N_CodeJam_Xml">CodeJam.Xml</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static class XNodeExtensions
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public NotInheritable Class XNodeExtensions
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<ExtensionAttribute>]
type XNodeExtensions =  class end
```

The XNodeExtensions type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Xml_XNodeExtensions_AttributeValueOrDefault">AttributeValueOrDefault(XElement, XName, String)</a></td><td>
Returns string value of optional attribute.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Xml_XNodeExtensions_AttributeValueOrDefault__1">AttributeValueOrDefault(T)(XElement, XName, Func(String, T), T)</a></td><td>
Returns value of optional attribute.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Xml_XNodeExtensions_ElementAltValueOrDefault__1">ElementAltValueOrDefault(T)</a></td><td>
Returns value of optional element.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Xml_XNodeExtensions_ElementValueOrDefault">ElementValueOrDefault(XElement, XName, String)</a></td><td>
Returns string value of optional element.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Xml_XNodeExtensions_ElementValueOrDefault__1">ElementValueOrDefault(T)(XElement, XName, Func(String, T), T)</a></td><td>
Returns value of optional element.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Xml_XNodeExtensions_ElementValueOrDefault__1_1">ElementValueOrDefault(T)(XElement, XName, Func(XElement, T), T)</a></td><td>
Returns value of optional element.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Xml_XNodeExtensions_RequiredAttribute">RequiredAttribute</a></td><td>
Returns attribute with name *name*, or throws an exception if attribute does not exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Xml_XNodeExtensions_RequiredElement">RequiredElement(XElement, XName)</a></td><td>
Returns child element with name *name*, or throws an exception if element does not exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Xml_XNodeExtensions_RequiredElement_1">RequiredElement(XElement, XName[])</a></td><td>
Returns child element with one of names in *names*, or throws an exception if element does not exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Xml_XNodeExtensions_RequiredRoot">RequiredRoot(XDocument)</a></td><td>
Returns *document* root, or throw an exception, if root is null.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Xml_XNodeExtensions_RequiredRoot_1">RequiredRoot(XDocument, XName)</a></td><td>
Returns *document* root, or throws an exception, if root is null or has another name.</td></tr></table>&nbsp;
<a href="#xnodeextensions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Xml">CodeJam.Xml Namespace</a><br />
# XNodeExtensions.RequiredAttribute Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns attribute with name *name*, or throws an exception if attribute does not exists.

**Namespace:**&nbsp;<a href="N_CodeJam_Xml">CodeJam.Xml</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static XAttribute RequiredAttribute(
	this XElement element,
	XName name
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function RequiredAttribute ( 
	element As XElement,
	name As XName
) As XAttribute
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member RequiredAttribute : 
        element : XElement * 
        name : XName -> XAttribute 

```


#### Parameters
&nbsp;<dl><dt>element</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">System.Xml.Linq.XElement</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">XElement</a>.</dd><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb347810" target="_blank">System.Xml.Linq.XName</a><br />Name of the attribute.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb300510" target="_blank">XAttribute</a><br />Attribute with specified name.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">XElement</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*element* or *name* is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/k6s18s52" target="_blank">XmlException</a></td><td>Attribute with specified name not found.</td></tr></table>

## See Also


#### Reference
<a href="T_CodeJam_Xml_XNodeExtensions">XNodeExtensions Class</a><br /><a href="N_CodeJam_Xml">CodeJam.Xml Namespace</a><br />
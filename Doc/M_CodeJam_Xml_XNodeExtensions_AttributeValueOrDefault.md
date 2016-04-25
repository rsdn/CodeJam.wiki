# XNodeExtensions.AttributeValueOrDefault Method (XElement, XName, String)
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns string value of optional attribute.

**Namespace:**&nbsp;<a href="N_CodeJam_Xml">CodeJam.Xml</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static string AttributeValueOrDefault(
	this XElement element,
	XName attrName,
	string defaultValue
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function AttributeValueOrDefault ( 
	element As XElement,
	attrName As XName,
	defaultValue As String
) As String
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member AttributeValueOrDefault : 
        element : XElement * 
        attrName : XName * 
        defaultValue : string -> string 

```


#### Parameters
&nbsp;<dl><dt>element</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">System.Xml.Linq.XElement</a><br />Element with attribute</dd><dt>attrName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb347810" target="_blank">System.Xml.Linq.XName</a><br />Attribute name.</dd><dt>defaultValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Default value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />Parsed value or *defaultValue* if attribute does not exist.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">XElement</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*element* or *attrName* is null.</td></tr></table>

## See Also


#### Reference
<a href="T_CodeJam_Xml_XNodeExtensions">XNodeExtensions Class</a><br /><a href="Overload_CodeJam_Xml_XNodeExtensions_AttributeValueOrDefault">AttributeValueOrDefault Overload</a><br /><a href="N_CodeJam_Xml">CodeJam.Xml Namespace</a><br />
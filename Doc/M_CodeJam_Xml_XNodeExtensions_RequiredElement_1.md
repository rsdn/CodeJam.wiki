# XNodeExtensions.RequiredElement Method (XElement, XName[])
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns child element with one of names in *names*, or throws an exception if element does not exists.

**Namespace:**&nbsp;<a href="N_CodeJam_Xml">CodeJam.Xml</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public static XElement RequiredElement(
	this XElement parent,
	params XName[] names
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function RequiredElement ( 
	parent As XElement,
	ParamArray names As XName()
) As XElement
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member RequiredElement : 
        parent : XElement * 
        names : XName[] -> XElement 

```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">System.Xml.Linq.XElement</a><br />Parent element.</dd><dt>names</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb347810" target="_blank">System.Xml.Linq.XName</a>[]<br />Possible names of the element.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">XElement</a><br />First element that match one of specified names.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">XElement</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*parent* or *names* is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/k6s18s52" target="_blank">XmlException</a></td><td>Element with one of specified names does not exists.</td></tr></table>

## See Also


#### Reference
<a href="T_CodeJam_Xml_XNodeExtensions">XNodeExtensions Class</a><br /><a href="Overload_CodeJam_Xml_XNodeExtensions_RequiredElement">RequiredElement Overload</a><br /><a href="N_CodeJam_Xml">CodeJam.Xml Namespace</a><br />
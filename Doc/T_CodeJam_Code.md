# Code Class
 

Assertions class.

Assertions class.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Code<br />
**Namespace:**&nbsp;<a href="N_CodeJam">CodeJam</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static class Code
```

**VB**<br />
``` VB
Public NotInheritable Class Code
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type Code =  class end
```

The Code type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Code_AssertArgument">AssertArgument(Boolean, String, String)</a></td><td>
Assertion for the argument value</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Code_AssertArgument_1">AssertArgument(Boolean, String, String, Object[])</a></td><td>
Assertion for the argument value</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Code_AssertState">AssertState(Boolean, String)</a></td><td>
State assertion</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Code_AssertState_1">AssertState(Boolean, String, Object[])</a></td><td>
State assertion</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Code_BugIf">BugIf(Boolean, String)</a></td><td>
Asserts if the given condition is satisfied.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Code_BugIf_1">BugIf(Boolean, String, Object[])</a></td><td>
Asserts if the given condition is satisfied.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Code_DisposedIf__1">DisposedIf(TDisposable)(Boolean, TDisposable)</a></td><td>
Assertion for object disposal</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Code_DisposedIf__1_1">DisposedIf(TDisposable)(Boolean, TDisposable, String)</a></td><td>
Assertion for object disposal</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Code_DisposedIf__1_2">DisposedIf(TDisposable)(Boolean, TDisposable, String, Object[])</a></td><td>
Assertion for object disposal</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Code_DisposedIfNull__2">DisposedIfNull(TResource, TDisposable)(TResource, TDisposable)</a></td><td>
Assertion for object disposal</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Code_DisposedIfNull__2_1">DisposedIfNull(TResource, TDisposable)(TResource, TDisposable, String)</a></td><td>
Assertion for object disposal</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Code_DisposedIfNull__2_2">DisposedIfNull(TResource, TDisposable)(TResource, TDisposable, String, Object[])</a></td><td>
Assertion for object disposal</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Code_InRange">InRange(Double, String, Double, Double)</a></td><td>
Assertion for the argument in range</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Code_InRange_1">InRange(Int32, String, Int32, Int32)</a></td><td>
Assertion for the argument in range</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Code_InRange__1">InRange(T)(T, String, T, T)</a></td><td>
Assertion for the argument in range</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Code_ItemNotNull__1">ItemNotNull(T)</a></td><td>
Ensures that all items in *arg* != `null`</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Code_NotNull__1">NotNull(T)(Nullable(T), String)</a></td><td>
Ensures that *arg* != `null`</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Code_NotNull__1_1">NotNull(T)(T, String)</a></td><td>
Ensures that *arg* != `null`</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Code_NotNullAndItemNotNull__1">NotNullAndItemNotNull(T)</a></td><td>
Ensures that *arg* and its all items != `null`</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Code_NotNullNorEmpty">NotNullNorEmpty</a></td><td>
Ensures that *arg* is not null nor empty</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Code_NotNullNorWhiteSpace">NotNullNorWhiteSpace</a></td><td>
Ensures that *arg* is not null nor white space</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Code_ValidCount">ValidCount(Int32, String)</a></td><td>
Asserts if the passed value is not a valid count.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Code_ValidCount_1">ValidCount(Int32, String, Int32)</a></td><td>
Asserts if the passed value is not a valid count.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Code_ValidIndex">ValidIndex(Int32, String)</a></td><td>
Assertion for index in range</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Code_ValidIndex_1">ValidIndex(Int32, String, Int32)</a></td><td>
Assertion for index in range</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Code_ValidIndexAndCount">ValidIndexAndCount</a></td><td>
Assertion for startIndex-count pair</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Code_ValidIndexPair">ValidIndexPair</a></td><td>
Assertion for from-to index pair</td></tr></table>&nbsp;
<a href="#code-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam">CodeJam Namespace</a><br />
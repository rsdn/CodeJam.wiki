# Sequence Class
 

Contains methods for sequence creation.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;CodeJam.Collections.Sequence<br />
**Namespace:**&nbsp;<a href="N_CodeJam_Collections">CodeJam.Collections</a><br />**Assembly:**&nbsp;CodeJam (in CodeJam.dll) Version: 1.1.0.0 (1.1.0.0)

## Syntax

**C#**<br />
``` C#
public static class Sequence
```

**VB**<br />
``` VB
Public NotInheritable Class Sequence
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type Sequence =  class end
```


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_Sequence_Create__1_1">Create(T)(T, Func(T, T))</a></td><td>
Creates a sequence from start value and next element factory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_Sequence_Create__1">Create(T)(T, Func(T, Boolean), Func(T, T))</a></td><td>
Creates a sequence from start value and next element factory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_Sequence_Create__2_1">Create(T, TResult)(T, Func(T, T), Func(T, TResult))</a></td><td>
Creates a sequence from start value and next element factory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_Sequence_Create__2">Create(T, TResult)(T, Func(T, Boolean), Func(T, T), Func(T, TResult))</a></td><td>
Creates a sequence from start value and next element factory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_Sequence_CreateSingle__1">CreateSingle(T)(Func(T))</a></td><td>
Creates a single element sequence.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_Sequence_CreateSingle__1_1">CreateSingle(T)(T)</a></td><td>
Creates a single element sequence.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_Sequence_CreateWhileNotNull__1">CreateWhileNotNull(T)(T, Func(T, T))</a></td><td>
Creates a sequence from start value and next element factory till factory returns null.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_Sequence_CreateWhileNotNull__2">CreateWhileNotNull(T, TResult)(T, Func(T, T), Func(T, TResult))</a></td><td>
Creates a sequence from start value and next element factory till factory returns null.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_Sequence_Random">Random(Int32)</a></td><td>
Creates infinite sequence of random int numbers;</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_Sequence_Random_1">Random(Int32, Int32)</a></td><td>
Creates infinite sequence of random int numbers;</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_CodeJam_Collections_Sequence_Random_2">Random(Int32, Int32, Int32)</a></td><td>
Creates infinite sequence of random int numbers;</td></tr></table>&nbsp;
<a href="#sequence-class">Back to Top</a>

## See Also


#### Reference
<a href="N_CodeJam_Collections">CodeJam.Collections Namespace</a><br />
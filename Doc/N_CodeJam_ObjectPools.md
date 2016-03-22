# CodeJam.ObjectPools Namespace
 _**\[This is preliminary documentation and is subject to change.\]**_

\[Missing <summary> documentation for "N:CodeJam.ObjectPools"\]


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_ObjectPools_ObjectPool_1">ObjectPool(T)</a></td><td>
Generic implementation of object pooling pattern with predefined pool size limit. The main purpose is that limited number of frequently used objects can be kept in the pool for further recycling. Notes: 1) it is not the goal to keep all returned objects. Pool is not meant for storage. If there is no space in the pool, extra returned objects will be dropped. 2) it is implied that if object was obtained from a pool, the caller will return it back in a relatively short time. Keeping checked out objects for long durations is ok, but reduces usefulness of pooling. Just new up your own. Not returning objects to the pool in not detrimental to the pool's work, but is a bad practice. Rationale: If there is no intent for reusing the object, do not use pool - just use "new".</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_ObjectPools_SharedPoolExtensions">SharedPoolExtensions</a></td><td>
The <a href="T_CodeJam_ObjectPools_ObjectPool_1">ObjectPool(T)</a> extension.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_CodeJam_ObjectPools_SharedPools">SharedPools</a></td><td>
Shared object pool for roslyn Use this shared pool if only concern is reducing object allocations. if perf of an object pool itself is also a concern, use ObjectPool directly. For example, if you want to create a million of small objects within a second, use the ObjectPool directly. it should have much less overhead than using this.</td></tr></table>

## Structures
&nbsp;<table><tr><th></th><th>Structure</th><th>Description</th></tr><tr><td>![Public structure](media/pubstructure.gif "Public structure")</td><td><a href="T_CodeJam_ObjectPools_PooledObject_1">PooledObject(T)</a></td><td>
The RAII object to automatically release pooled object when its owning pool.</td></tr></table>

## Delegates
&nbsp;<table><tr><th></th><th>Delegate</th><th>Description</th></tr><tr><td>![Public delegate](media/pubdelegate.gif "Public delegate")</td><td><a href="T_CodeJam_ObjectPools_ObjectPool_1_Factory">ObjectPool(T).Factory</a></td><td /></tr></table>&nbsp;

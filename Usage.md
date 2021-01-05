# Including the ECS
Insight ECS can be used with a single header. Simply `#include "ECS/ECS.h"`. No other libraries need to be linked or compiled.

# The World
The world is the heart of Insight ECS. It holds maps containing the raw data for each component type in the application. With this, you will need a world to create and destroy components. Creating one is simple: <br/>
`ECS::World MyWorld;` <br/>
Note: The world and all maps in it are cleaned up when it goes out of scope. <br/>

# Actors
Traditionally in an ECS, the term entity is used to describe a collection of components. This is true for Insight ECS, though the term "Actor" is used instead. To create an actor: <br/>
`Actor_t MyActor = MyWorld.CreateActor();` <br/>
You can validate an actor was created successfully or by checking an actor is not destroyed with `ECS::IsValidActor(MyActor)`.

# Attaching/Detaching components
Actors are little more than id representing a larger collection of components. The world manages these components including creation and deletion. <br/>
`MyComponent* pComp = MyWorld.AddComponent<MyComponent>(MyActor, 1, "Hello");` <br/>
Add the actor it belongs to as well as any parameters the component's constructor will need. <br/>
Removing components can be done as: <br/>
`MyWorld.RemoveComponentbyId<MyComponent>(pComp->GetId());`

# Systems
Actors do not directly access components for iteration or modification. Instead, Systems iterate on them. The components themselves have no state, they are just data that is consumed by the system. Thus, systems are an essential part of any entity-component system. Creating one in Insight ECS can be done like: <br/>
`MySystem Sys(MyWorld);` <br/>
To execute the system simply call `Sys.Execute();` Typically this is done once per frame in a game context. <br/>
For the best performance, it is recommended you use range-based `for` loops inside `.Execute()` as this will allow the ECS to cache data more effectively. For instance, in a Mesh processing system, you might have something like this in `.Execute()` <br/>
`
auto& Components = GetRawComponentData();
`
<br/>
`
for(Comp : Components) { SendToGPU(Comp.VertexBuffer); }
`
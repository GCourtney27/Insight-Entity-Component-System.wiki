# The World
The world is the heart of Insight ECS. It holds maps containing the raw data for each component type in the application. With this, you will need a world to create and destroy components. Creating one is simple: </br>
`ECS::World MyWorld;` </br>

# Actors
Traditionally in an ECS, the term entity is used to describe a collection of components. This is true for Insight ECS, though the term "Actor" is used instead. To create an actor: </br>
`Actor_t MyActor = MyWorld.CreateActor();` </br>
You can validate an actor was created successfully or by checking an actor is not destroyed with `ECS::IsValidActor(MyActor)`.

# Attaching/Detaching components
Actors are little more than id representing a larger collection of components. The world manages these components including creation and deletion. </br>
`MyComponent* pComp = MyWorld.AddComponent<MyComponent>(MyActor, 1, "Hello");` </br>
Add the actor it belongs to as well as any parameters the component's constructor will need. </br>
Removing components can be done as: </br>
`MyWorld.RemoveComponentbyId<MyComponent>(pComp->GetId());`

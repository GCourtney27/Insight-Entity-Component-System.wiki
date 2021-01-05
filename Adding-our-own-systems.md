# Creating Custom Systems
In an ECS, components have no state. Instead, systems have a state that is read from components or given to them explicitly. Without systems, there is little use for an ECS. In Insight ECS you can create your own systems as follows: <br/>
`
class GeometryProcessor : public ECS::GenericSystem<StaticMesh> {};
`
<br/>
Each system must be derived off of `GenericSystem<T>` (where `T` is the component type the system will be executing on) and be given arguments: A reference to the `ECS::World` and an optional debug name. <br/>
`
// Default constructor
`
<br/>
`
GeometryProcessor(ECS::World& World) : GenericSystem<StaticMesh>(World, "Geometry processing system") {}
`
# Consuming Components
Each system executes on the batch of components owned by the `ECS:World`. Where you get to decide what happens during execution happens in `.Execute()` 
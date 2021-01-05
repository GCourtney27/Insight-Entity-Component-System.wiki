Example usage can be found in ["Development/Components.h"](https://github.com/GCourtney27/Insight-Entity-Component-System/blob/master/Development/Components.h)
# Creating Custom Components
Each component in Insight ECS must derive from the `ECS::ComponentBase<T>` class where `T` is the name of the component class. Components use the [CRTP pattern](https://en.wikipedia.org/wiki/Curiously_recurring_template_pattern) pattern for easier access to data as well as optimized vtable usage. To create a component: <br/>
`
struct StaticMesh : public ECS::ComponentBase<StaticMesh> {};
`<br/>
Is is also _highly_ recomended you create copy, and move constructors for each component.

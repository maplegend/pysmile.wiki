# Component
Component is an object that animate and add logic to entities. For example, add moving, collisions or allows a player to collect coins.

## Examples
### Enity and components
```python
entity.add_component(SomeComponent()) # Added component to entity and called Component's applied_on_entity method
entity.get_component(SomeComponent) # Return first component if exists. If component doesn't exists returned None
entity.get_components(SomeComponent) # Returns all instanses of component that applied on entity
entity.contains_component(SomeComponent) # Check if component applied on entity
entity.remove_component(SomeComponent) # Remove all instances of component
```
### Create custom component
```python
class MoveComponent(Component): # Inherit new component from base component
    def __init__(self, speed):
        super().__init__()
        self.speed = speed
        self.entity = None

    def update(self, event):
        if entity is None: # Check if entity exists
            return
        transform = self.entity.get_component(TransformComponent) # Get transform component
        transform.position.x += self.speed # Increase x position

    def applied_on_entity(self, entity): # Method that called every time when the component applied on an entity 
        self.entity = entity
        # Bind update event to 'update' function i.e. update will be called every tick
        entity.event_manager.bind(UpdateEvent, self.update) 

```
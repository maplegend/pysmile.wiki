# Entity
Entity is an object at the scene, it can be a player, tree, wall or enemy. To render, animate or add logic to an entity, components can be used.
## Example
### Add component to entity
```python
entity = Entity() # Create new entity
entity.add_component(SomeComponent()) # Add component to the entity
```
### Create a moving player
```python
player = Entity() # Create player entity
player.add_component(TransformComponent(Vector2(100, 100))) # Specify player position
player.add_component(MoveComponent(1, 2)) # Add moving component that allows player to move 
# Bind moving keys
key_bindings = [[pygame.K_a], [pygame.K_d], [pygame.K_w], [pygame.K_s]] # [left key, right key, up key, down key]
player.add_component(KeyControlComponent(key_bindings))
```
### Render entity
```python
image_renderer = ImageRenderer("assets/image.png") # Create an image renderer
size = (1000, 1000) # Specify on screen size of an entity, how big will be entity when it will be rendered
enity.add_component(RendererComponent(image_rednerer, size)) # Add renderer component
```
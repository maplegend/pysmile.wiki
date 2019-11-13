# Renderer
Renderer is showing an entity representation on the screen. It has a `render(rect, entity)` method that called every frame and should draw the entity on the screen.
## Examples
### Hello world renderer
```python
# This renderer will draw hello world text
class HelloWorldRenderer(Renderer):
    def __init__(self, screen):
        super().__init__()
        self.screen = screen

    def render(self, rect, entity): # Called every frame
        text = self.font.render("Hello world", True, black, white)
        self.screen.fill(white)
        self.screen.blit(text, (0, 0, rect.width, rect.height))
```

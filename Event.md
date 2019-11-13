# Event
Event represents some occasion that can happen in the game. For example, every tick UpdateEvent triggered or when the user pressed a key KeyPress event triggered. Through EventManager it can be bound to a function and then the function will be called every time when the event triggered. Also, through EventManager it possible to trigger an event.
## Examples
### Bind update event
```python
event_manager.bind(UpdateEvent, self.update) # Bind update event to update method
# This method will be called every time when the event triggered
def update(event):
    pass
```
### Trigger event
```python
event_manager.trigger_event(KeyPressedEvent(1)) # Trigger key pressed event
```
### Create custom event
```python
# Create an event class
class IncreaseScore:
    def __init__(self, score):
        self.score = score

# Trigger event when player score changed
def player_collect_score_point(new_score):
    player_entity.event_manager.trigger_event(IncreaseScore(new_score))

#Bind event to update HUD
event_manager.bind(IncreaseScore, self.update_hud_score)
def update_hud_score(event):
    score_text.set_text(str(event.score))
```

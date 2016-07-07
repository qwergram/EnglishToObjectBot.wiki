# English Hierarchy

# Create Python Object
Bot requires the following information to create a Python object:
- Class Name
- Attributes it should have

So if the user types something like:
> Cortana, Create a Bike object with Tires, wheel sizes, bike type and gear states.

The bot should create something that looks like this:
```
class Bike(object):

    def __init__(self, tires, wheel_sizes, bike_type, gear_states):
        self.tires = tires
        self.wheel_sizes = wheel_sizes
        self.bike_type = bike_type
        self.gear_states = gear_states

```

If you are missing any information, for example you just say
> Cortana, Create a bike object for me.

The bot should ask

> Alright, what kind of attributes should I add?

# Small talk
The bot should also be smart enough to know when the user is trying to be polite (e.g. asking vs telling)
It should also be able to respond to questions like "How are you?".
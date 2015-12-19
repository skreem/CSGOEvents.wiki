# Event System
The event system is contained within `src/main/java/me/skreem/event`
It is an extraction of @gcflames5/CustomEvents, and is based off of [Bukkit's event system](http://wiki.bukkit.org/Event_API_Reference). 


## Introduction
Events are how CSGOEvents tells clients (you, the implementer of CSGOEvents) that something happened in CSGO. See `src/main/java/me/skreem/game/events` to see the predefined events. All events are subclasses of either Event or something that eventually extends Event. Events defined by CSGOEvents are subclasses of `NotifyEvent`. Currently there isn't a clear way to define your own methods (you would need to be receiving the JSON to know when to call it), so I recommend you fork this library, add your event, and PR it back into this repo. 

## Basics
The following is an example of listening for a bomb explosion.
    @EventHandler
    public void onBombExplode(BombExplodeEvent event) {
        // Your code here...
    }

The @EventHandler is the most important part of this all. It marks your method as a callback method, meaning that CSGOEvents will invoke it if the parameter (BombExplodeEvent) happens. Thus, if the bomb explodes, CSGOEvents will tell all the listeners to invoke methods with @EventHandler and a parameter matching BombExplodeEvent.

### Adding the listener
CSGOEvents does not know that your listener exists. 
The first thing your class must do is implement the Listener interface.
For example:
    public final class BombExplodeListener implements Listener {
        @EventHandler
        public void onBombExplode(BombExplodeEvent event) {
            // Your code here...
        }
    }

The second thing is registering your listener. This can be done with:

`Event.addListener(instance of listener);`

So for the BombExplodeListener example:

`Event.addListener(new BombExplodeListener ());`


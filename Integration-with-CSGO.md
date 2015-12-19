# CS Integration
All the code in `src/main/java/me/skreem/game/net` is meant to handle a connection with CSGO's gamestate integration system. 

The `Server` object can be created, then the method `start(port)` can be called with any port specified, so long as it matches the `cfg` file used to integrate. The server defers handling any POST requests to `HttpEventHandler`, which takes the JSON posted by the game and turns them into the POJO objects. It also handles parsing out specific data and calling events. Currently (as of 12/19/15), the following bomb events are supported:
* Bomb explosion
* Bomb defuse
* Bomb plant

I will accept any added events, as they are necessary for a truly "complete" event system.
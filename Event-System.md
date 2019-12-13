The event system is used to handle running code at certain stages of the game.
To use the event system on a class, make the class implement the IEventHandler interface.

```c#
public class Test : MonoBehaviour, IEventHandler{
}
```

Then create a method that has the parameter for the type of event you want to listen for.

```c#
public class Test : MonoBehaviour, IEventHandler{
    public void onGameOver(GameOverEvent evt){
    }
}
```
Next add in the following above the method:
```c#
public class Test : MonoBehaviour, IEventHandler{
    [EventHandler]
    public void onGameOver(GameOverEvent evt){
    }
}
```
Finally, tell the api to use the event methods within your class.

```c#
public class Test : MonoBehaviour, IEventHandler{
    void Start(){
        EventHandler.registerHandler(this);
    }

    [EventHandler]
    public void onGameOver(GameOverEvent evt){
    }
}
```
## Multiple Events in one Class
Multiple Events can be done in one class. All you do is add a new method. You can even have two of the same events in one class!
```c#
public class Test : MonoBehaviour, IEventHandler{
    void Start(){
        EventHandler.registerHandler(this);
    }

    [EventHandler]
    public void onGameOver(GameOverEvent evt){
    }

    [EventHandler]
    public void onGameOver2(GameOverEvent evt){
    }

    [EventHandler]
    public void onPlayerDamage(PlayerDamageEvent evt){
    }
}
```
The name of the methods do not matter since the events are called via reflection.
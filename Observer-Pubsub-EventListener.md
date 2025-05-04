The Observer pattern is a way to avoid direct communication between a Model and others who should know about the state of that Model. Usually, these are Views, but sometimes they can be other Models. It may also be called Publisher/Subscriber.

A much more common name, on the web, or on Swing, is the EventListener, or Listener, for short. I (MV) think the popularity of this abstraction and naming pattern is due to it being more understandable than Subscriber or Observer. Therefore, we should adopt the convention that wherever we have this loosely coupled communication, we use the term _ThingListener_ where _Thing_ is the thing being listened to, or the event being broadcast. 
- Another benefit is that _Thing_ doesn't have to change it's name
- We can also make it Listeners, plural, if we want to introduce many of them
- If the _Thing_ being listened to, is not a thing at all, but an event, then the Listener can be called _EventNameListener_, with methods taking the EventName as an argument

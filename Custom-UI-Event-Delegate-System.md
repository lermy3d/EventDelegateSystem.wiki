Welcome to the EventDelegateSystem wiki!

When we started making our own custom version of a UI Event System based on previous implementations we decided to share our project with the community. We are giving the code for free as we wanted that anyone could feel welcome to improve it and perfect it.

So back into the code, the Event System is very easy and straightforward to use, lets take a look at our example snippet:

> using UIEventDelegate;
>
> public class EventTest : MonoBehaviour

> {

>     public ReorderableEventList OnEnableEvents;
>
>     void OnEnable()
>     {
>         if (OnEnableEvents.List.Count > 0)
>             EventDelegate.Execute(OnEnableEvents.List);
>     }
> }

As you can see you only need to include the UIEventDelegate namespace in your script, and declare your own list of events using the ReorderableEventList type. At this point you can switch to Unity if you want to and you will able to see the OnEnableEvents list that we can edit as we want, but we still need to tell that list when we want to execute our events.

In this case we are notifying when this script has being enabled so we execute our event list on the OnEnable method that Unity will call for us.

You can declare as many lists as events you want or need to create.

Feel free to try and play with the system and give us your feedback or comments at the [Unity Forums](https://forum.unity3d.com/threads/custom-ui-event-system-revamped.353544).


Enjoy!
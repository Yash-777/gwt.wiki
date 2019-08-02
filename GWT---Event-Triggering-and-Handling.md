#### GWT BuiltIn Events

GWT [Interface EventHandler](http://www.gwtproject.org/javadoc/latest/com/google/gwt/event/shared/EventHandler.html): On Widgets define your applications input and output with the user.

#### UIObject [Listening for events](http://www.gwtproject.org/doc/latest/tutorial/manageevents.html)

Widget as the base class for the majority of user-interface objects. [Widget](http://www.gwtproject.org/doc/latest/DevGuideUiWidgets.html) adds support for receiving events from the browser and being added directly to [panels](http://www.gwtproject.org/javadoc/latest/com/google/gwt/user/client/ui/Panel.html).

> Button: We an adding event listeners to a button like the following ways, [Button.addClickHandler()](http://www.gwtproject.org/doc/latest/tutorial/manageevents.html), [Button.addEventListener()](http://www.gwtproject.org/doc/latest/polymer-tutorial/elements-applogic.html)

```java
Button saveButton = new Button("SAVE");
saveButton.setId("saveButton");
// AddListener Adapter (OR) Listen for mouse events on the Save button.
saveButton.addListener(new ButtonListenerAdapter() {    | saveButton.addClickHandler(new ClickHandler() {
    public void onClick(Button button, EventObject e) { |   public void onClick(ClickEvent event) {
        // ...                                          |     // ....
    }// we can multiple onMouseOver,onMouseOut..        |   }
});                                                     | });

myViewComponent.addButton(saveButton);
```

> [CheckBox](http://www.gwtproject.org/javadoc/latest/com/google/gwt/user/client/ui/CheckBox.html): A standard check box widget. ![](http://www.gwtproject.org/javadoc/latest/com/google/gwt/user/client/ui/doc-files/CheckBox.png)

```java
CheckBox checkBox = new CheckBox("My Check Box");
checkBox.getElement().getStyle().setProperty("fontFamily", "tahoma,arial,helvetica,sans-serif");
// checkBox.addStyleName("myStyle");

// Hook up a handler to find out when it's clicked.
checkBox.addClickHandler(new ClickHandler() {
    @Override public void onClick(ClickEvent event) {
        boolean value = ((CheckBox) event.getSource()).getValue();
        // ... gui changes => model changes
    }
});
```

```java
Menu contextMenu = new Menu();
Item editItem = new Item("Edit");
contextMenu.addItem(editItem);
editItem.addListener(new BaseItemListenerAdapter() {
    @Override public void onClick(BaseItem item, EventObject e) {
        // ...
    }
}
```

---

#### User Defined Events

MyClass extends Listener « In-order to implement handleEvent function.


Example Post Ref: [Simple Event Dispatcher for Game](https://codereview.stackexchange.com/q/151473/168515)

```java
public interface Event extends Serializable {
    public EventId getId();
}
public interface Listener {
    public void handleEvent(Event e);
}
public class EventId implements Serializable {
    private String eventName; // getters fun.
    public EventId(String eventName) { this(eventName, false); }

    // Eclipse generated code: https://www.baeldung.com/java-eclipse-equals-and-hashcode
    public int hashCode() {
        final int prime = 31;
        int result = 1;
        result = prime * result    + ((eventName == null) ? 0 : eventName.hashCode());
        return result;
    }
    public boolean equals(Object obj) {
        if (this == obj) return true;
        if (obj == null) return false;
        if (!(obj instanceof EventId)) return false;
        final EventId other = (EventId) obj;
        if (eventName == null) {
            if (other.eventName != null) return false;
        } else if (!eventName.equals(other.eventName))
            return false;
        return true;
    }
}
// The central event dispatcher (Singleton). All methods are static, and no instance is created.
public class EventDispatcher {
    private static Map<EventId, Set<Listener>> registeredListeners = new HashMap<EventId, Set<Listener>>();
    private EventDispatcher() { } // Hide constructor

    public static void registerEventListener(final EventId eventId, final Listener listener) { // addListener
        if (eventId == null || listener == null) return;
        Set<Listener> listeners = registeredListeners.get(eventId);
        if (listeners == null) {
            listeners = new HashSet<Listener>();
            registeredListeners.put(eventId, listeners);
        }
        listeners.add(listener);
    } // To unRegisterEventListener remove from Map.

    // Dispatches an event to all registered listeners.
    public static void dispatchEvent(final Event event) {
        if (event == null || event.getId() == null) return;
        final Set<Listener> listeners = registeredListeners.get(event.getId());
        if (listeners == null || listeners.size() == 0) return;

        for (Listener listener : new HashSet<Listener>(listeners)) {
            listener.handleEvent(event); // Notify listeners;
        }
    }
}
```


> On calling `registerEventListener(eventId, listnerImplFun)` we will add event/id to `registeredListeners` static variable.

> On calling `dispatchEvent(eventId)` this function identifies the event/id form `registeredListeners`. if found then calls corresponding handlerFunction to execute.

#### [The Dispatcher](https://symfony.com/doc/2.0/components/event_dispatcher/introduction.html#the-dispatcher)

The dispatcher is the central object of the event dispatcher system. In general, a single dispatcher is created, which maintains a registry of listeners. When an event is dispatched via the dispatcher, it notifies all listeners registered with that event.

The dispatch() method notifies all listeners of the given event. It takes two arguments.

 * Single Event ID for a Class

```java
EventDispatcher.dispatchEvent(new MyEvent());

EventDispatcher.registerEventListener(MyEvent.ID, viewObj); // View class contains handler function.

EventDispatcher.registerEventListener(MyEvent.ID, new Listener() {
    public void handleEvent(Event e) {
        onMyEventRaisedFuntion();
    }
});

public class MyEvent implements Event {
    // EventName as FullyClasified ClassName - Inorder to Identify 
    static String eventName = "com.example.foo.events.MyEvent"; // "myResponseEvent"
    public static final EventId ID = new EventId(eventName);
    
    public EventId getId() {
        return id;
    }
}
```

 * Multiple Event ID's in a Single Class

```java
public class MyEventSList implements Event {
    public static final EventId Event1 = new EventId("com.example.foo.events.MyEventSList#Event1");
    public static final EventId Event2 = new EventId("com.example.foo.events.MyEventSList#Event2");
    
    private EventId id;
    /** @depricated should be used for serialization only! */
    public MyEventSList() { }
    public MyEventSList(EventId id) {
        this.id = id;
    }

    public EventId getId() {
        return id;
    }
}

// Event raised/dispatched class
EventDispatcher.dispatchEvent(new MyEventSList(MyEventSList.Event1));
EventDispatcher.dispatchEvent(new MyEventSList(MyEventSList.Event2));

// Event Registered Class with handler function.
EventDispatcher.registerEventListener(MyEventSList.Event1, this);
EventDispatcher.registerEventListener(MyEventSList.Event1, this);

public void handleEvent(Event e) {
    if (e instanceof MyEventSList) {
        if (MyEventSList.Event1.equals(((MyEventSList) e).getId())) {
            onMyEventRaisedFuntion_Event1();
            return;
        } else if (MyEventSList.Event2.equals(((MyEventSList) e).getId())) {
            onMyEventRaisedFuntion_Event2();
            return;
        }
    } else if (e instanceof MyEvent) {
        onMyEventRaisedFuntion();
    }
}
```
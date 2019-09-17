#### Events


```java
public interface ApplicationEvent extends java.io.Serializable {
    public ApplicationEventId getId();
}

public interface ApplicationEventListener {
    public void handleEvent(ApplicationEvent e);
}
```
`ApplicationEventId` and `MultipleEventsOfClass`
```java
public class ApplicationEventId implements java.io.Serializable {

    private static final long serialVersionUID = 1L;
    private String eventName;

    public ApplicationEventId(String className) {
        this.eventName = className;
    }

    public String getClassName() {
        return eventName;
    }
    
    @Override
    public String toString() {
        return "EventId [className=" + eventName +"]";
    }

    // Eclipse generated code: https://www.baeldung.com/java-eclipse-equals-and-hashcode
    public int hashCode() {
        final int prime = 31;
        int result = 1;
        result = prime * result + ((eventName == null) ? 0 : eventName.hashCode());
        //result = prime * result + (serverEvent ? 1231 : 1237);
        return result;
    }

    public boolean equals(Object obj) {
        if (this == obj) return true;
        if (obj == null) return false;
        if (!(obj instanceof ApplicationEventId)) return false;
        final ApplicationEventId other = (ApplicationEventId) obj;
        if (eventName == null) {
            if (other.eventName != null)
                return false;
        } else if (!eventName.equals(other.eventName)) {
            return false;
        }
        //if (serverEvent != other.serverEvent) return false;
        return true;
    }
}
```

```java
public class MultipleEventsOfClass implements ApplicationEvent {

    private static final long serialVersionUID = 1L;
    private ApplicationEventId id;
    // for serialization only
    public MultipleEventsOfClass() { }

    public MultipleEventsOfClass(ApplicationEventId id) {
        this.id = id;
    }

    public ApplicationEventId getId() {
        return id;
    }
}
```

---

`ClassWithSingleEvent`: Event with separate class, So that event can carry some instance data with it.
`ClassWithMultipleEvents`: Multiple Events with in the same class, Which will not carry extra information.

```java
public class ClassWithSingleEvent implements ApplicationEvent {
    public static final ApplicationEventId ID = new ApplicationEventId("com.java.events.ClassWithSingleEvent");
    public ApplicationEventId getId() {
        return ID;
    }
}

public class ClassWithMultipleEvents {
    public static final ApplicationEventId first = new ApplicationEventId("com.java.events.ClassWithMultipleEvents.first");
    public static final ApplicationEventId second = new ApplicationEventId("com.java.events.ClassWithMultipleEvents.second");
    public static final ApplicationEventId third = new ApplicationEventId("com.java.events.ClassWithMultipleEvents.third");
}
```

---

> EventStore

```java
public class EventStore {
    private static Map<ApplicationEventId, Set<ApplicationEventListener>> store = new HashMap<ApplicationEventId, Set<ApplicationEventListener>>();
    
    // Hide constructor
    private EventStore() { }
    
    public static void registerEventListener(final ApplicationEventId eventId, final ApplicationEventListener listener) {
        if (eventId == null || listener == null) return;
        
        Set<ApplicationEventListener> listeners = store.get(eventId);
        if (listeners == null) {
            listeners = new HashSet<ApplicationEventListener>();
            store.put(eventId, listeners);
        }
        listeners.add(listener);
    }

    public static boolean unregisterEventListener(final ApplicationEventId eventId, final ApplicationEventListener listener) {
        if (eventId == null) return false;
        
        Set<ApplicationEventListener> listeners = store.get(eventId);
        if (listeners != null) {
            return listeners.remove(listener);
        }
        return false;

    }

    // Dispatches an event to all registered listeners.
    public static void dispatchEvent(final ApplicationEvent event) {
        if (event == null || event.getId() == null) return;
        
        final Set<ApplicationEventListener> listeners = store.get(event.getId());
        if (listeners == null || listeners.size() == 0) return;

        for (ApplicationEventListener listener : new HashSet<ApplicationEventListener>(listeners)) {
            listener.handleEvent(event);
        }
    }

    // Returns the number of listeners.
    public static int getNumberOfListeners() {
        int numberOfListeners = 0;
        for (Set<ApplicationEventListener> listeners : store.values()) {
            numberOfListeners += listeners.size();
        }
        return numberOfListeners;
    }

    // Returns the number of listeners for a given event.
    public static int getNumberOfListenersForEvent(final ApplicationEventId eventId) {
        final Set<ApplicationEventListener> listeners = store.get(eventId);
        return (listeners == null) ? 0 : listeners.size();
    }
}
```

---

Example Main Class:

```java
public class EventRegisterAndHandlerClass implements ApplicationEventListener {
    public static void main(String[] args) {
        EventRegisterAndHandlerClass obj = new EventRegisterAndHandlerClass();
        
        obj.registerEvents();
        
        java.util.Timer t = new java.util.Timer();
        t.schedule( 
                new java.util.TimerTask() {
                    @Override
                    public void run() {
                        obj.dispatchEvents();
                        
                        t.cancel();
                    }
                }, 1000 * 2
        );
        
    }
    private void dispatchEvents() {
        EventStore.dispatchEvent(new ClassWithSingleEvent());
        
        EventStore.dispatchEvent(new MultipleEventsOfClass(ClassWithMultipleEvents.first));
        EventStore.dispatchEvent(new MultipleEventsOfClass(ClassWithMultipleEvents.second));
    }
    private void registerEvents() {
        
        // Inner Class Implementation function.
        EventStore.registerEventListener(ClassWithSingleEvent.ID, new ApplicationEventListener() {
            public void handleEvent(ApplicationEvent e) {
                if (e instanceof ClassWithSingleEvent) {
                    System.out.println("registerEventListener() : ClassWithSingleEvent.ID");
                }
            }
        });
        
        EventStore.registerEventListener(ClassWithMultipleEvents.first, new ApplicationEventListener() {
            public void handleEvent(ApplicationEvent e)
            {
                if (e instanceof MultipleEventsOfClass ) {
                    ApplicationEventId id = ((MultipleEventsOfClass) e).getId();
                    if (ClassWithMultipleEvents.first.equals(id) ) {
                        System.out.println("registerEventListener() : ClassWithMultipleEvents.first");
                    }
                }
            }
        });
        
        // Class level implementation function.
        EventStore.registerEventListener(ClassWithMultipleEvents.second, this);
    }

    @Override
    public void handleEvent(ApplicationEvent e) {
        
        if (e instanceof MultipleEventsOfClass ) {
            ApplicationEventId id = ((MultipleEventsOfClass) e).getId();
            if (ClassWithMultipleEvents.second.equals(id) ) {
                System.out.println("handleEvent() : ClassWithMultipleEvents.second");
            }
        }
    }
}
```
#### com.google.gwt.user.client.ui

#### UIObject [Listening for events](http://www.gwtproject.org/doc/latest/tutorial/manageevents.html)

class [Widget](http://www.gwtproject.org/javadoc/latest/com/google/gwt/user/client/ui/Widget.html)

The base class for the majority of user-interface objects. Widget adds support for receiving events from the browser and being added directly to [panels](http://www.gwtproject.org/javadoc/latest/com/google/gwt/user/client/ui/Panel.html).

> Button
 We an adding event listeners to a button like the following ways, [Button.addClickHandler()](http://www.gwtproject.org/doc/latest/tutorial/manageevents.html), [Button.addEventListener()](http://www.gwtproject.org/doc/latest/polymer-tutorial/elements-applogic.html)
  
Example of Button.addListener(), EventDispatcher.registerEventListener(),dispatchEvent().
```java
package com.example.foo.events
public class MyEvent implements Event {
    static final EventId ID = new EventId("com.example.foo.events.MyEvent");
    public EventId getId() {
        return ID;
    }
}

//Class1 - ObjectInitialized
EventDispatcher.registerEventListener(MyEvent.ID, new Listener() {
    public void handleEvent(Event e) {
        if (e instanceof MyEvent) {
            // ...
            return;
        }
    }
});
Button saveButton = new I18nButton("SAVE");
saveButton.setId("saveButton");
// AddListener Adapter (OR) Listen for mouse events on the Save button.
saveButton.addListener(new ButtonListenerAdapter() {    | saveButton.addClickHandler(new ClickHandler() {
    public void onClick(Button button, EventObject e) { |   public void onClick(ClickEvent event) {
        // ...                                          |     // ....
    }// we can multiple onMouseOver,onMouseOut..        |   }
});                                                     | });

myViewComponent.addButton(saveButton);

//Form Class2 - RPC Call
EventDispatcher.dispatchEvent(new MyEvent());
```

> [CheckBox](http://www.gwtproject.org/javadoc/latest/com/google/gwt/user/client/ui/CheckBox.html)

A standard check box widget. ![](http://www.gwtproject.org/javadoc/latest/com/google/gwt/user/client/ui/doc-files/CheckBox.png)

Simple CheckBox
```html
<input type="checkbox" value="on" id="gwt-uid-23" tabindex="0" checked="">
```
```java
CheckBox checkBox = new CheckBox("My Check Box");
checkBox.getElement().getStyle().setFontSize(10, Unit.PT);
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

```html
// com.gwtext.client.widgets.form::class FieldSet extends Panel
// myFieldSet.add(new CheckBox().setValue(true));
<img class="checkbox" src="js/ext/resources/images/default/menu/unchecked.gif" id="ext-gen2248">
<img class="checkbox" src="js/ext/resources/images/default/menu/checked.gif"   id="ext-gen3559">
```
 * Row CheckBox
```css
// js/ext/resources/images/default/grid/row-check-sprite.gif
.x-grid3-row-selected .x-grid3-row-checker, .x-grid3-hd-checker-on .x-grid3-hd-checker {
    background-position: -23px 2px;
}
```

---

#### com.gwtext.client.data.PagingMemoryProxy

[fiddle.sencha](https://fiddle.sencha.com/#fiddle/8ia&view/editor)
```java
PagingMemoryProxy proxy = new PagingMemoryProxy(new Object[0][0]);
```
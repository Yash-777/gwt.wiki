#### Date & Time

```java
String startDateStr = "24.08.2019", endDateStr = "24.08.2019", formatStr = "dd.MM.yyyy";
```

> GWT Client [com.google.gwt.i18n.client.DateTimeFormat](http://www.gwtproject.org/javadoc/latest/com/google/gwt/i18n/client/DateTimeFormat.html) extends [com.google.gwt.i18n.shared.DateTimeFormat](http://www.gwtproject.org/javadoc/latest/com/google/gwt/i18n/shared/DateTimeFormat.html)

```java
public static Date formatDateGWT(String dateStr, String formatStr) {
    DateTimeFormat dateFormat = com.google.gwt.i18n.client.DateTimeFormat.getFormat(formatStr);
    return dateFormat.format(dateStr);
}
// Parses a String for a Date, gives back a java.util.Date.
public static Date parseDateGWT(String dateStr, String formatStr) {
    DateTimeFormat dateFormat = com.google.gwt.i18n.client.DateTimeFormat.getFormat(formatStr);
    return dateFormat.parse(dateStr);
}
```

> GWT Server Java

```java
public static String formatDate(Date date, String formatStr) {
    java.text.DateFormat dateFormat = new java.text.SimpleDateFormat(formatStr);
    dateFormat.setLenient(false);
    return dateFormat.format(date);
}
public static String parseDate(Date date, String formatStr) {
    java.text.DateFormat dateFormat = new java.text.SimpleDateFormat(formatStr);
    dateFormat.setLenient(false);
    return dateFormat.parse(date);
}
```



#### Timer Tasks

> GWT Core Timer: JavaScript
```java
new com.google.gwt.user.client.Timer() {
    public void run() {
        // do some action.
    }
}.schedule(1000 * 30);
```
> GWT Server Timer: Java
```java
java.util.Timer t = new java.util.Timer();
t.schedule( 
    new java.util.TimerTask() {
        @Override
        public void run() {
            
            // close the thread
            t.cancel();
        }
    }, 1000 * 30
);
```

---

#### Panel [_docs_](http://gwt-ext.com/docs/2.0.4/com/gwtext/client/widgets/Panel.html)

A panel is a simple container that allows other elements to be placed into it, especially visual user interface elements.

> [samples.gwtproject.org](http://samples.gwtproject.org)

 * [Split Layout Panel](http://samples.gwtproject.org/samples/Showcase/Showcase.html#!CwSplitLayoutPanel)
 
   Give users the freedom to decide how to allocate space using this split panel.

 * [Disclosure Panel](http://samples.gwtproject.org/samples/Showcase/Showcase.html#!CwDisclosurePanel)
 
   A Disclosure Panel will show or hide its contents when the user clicks on the header text. The contents can be simple text, or any Widget, such as an image or advanced options in a form.
   
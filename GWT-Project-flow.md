#### Client-side code

Client-side code describes how to create an [**entry-point**](http://www.gwtproject.org/javadoc/latest/com/google/gwt/core/client/EntryPoint.html) (code that executes when the user starts the application) into a client-side application. When your application is sent across a network to a user, it runs as JavaScript inside their web browser.

```java
public class Hello implements EntryPoint {

  public void onModuleLoad() {
    Button b = new Button("Click me", new ClickHandler() {
      public void onClick(ClickEvent event) {
        Window.alert("Hello, AJAX");
      }
    });

    RootPanel.get().add(b);
  }
}
```

> [RootPanel](http://www.gwtproject.org/javadoc/latest/com/google/gwt/user/client/ui/RootPanel.html): The panel to which all other widgets must ultimately be added. RootPanels are never created directly. Rather, they are accessed via get(). Most applications will add widgets to the default root panel in their **EntryPoint.onModuleLoad()** methods.

#### [Creating Services](http://www.gwtproject.org/doc/latest/DevGuideServerCommunication.html)
In order to define your RPC interface, you need to:

 1) Define an interface for your service that extends RemoteService and lists all your RPC methods.
 2) Define a class to implement the server-side code that extends RemoteServiceServlet and implements the interface you created above.
 3) Define an asynchronous interface to your service to be called from the client-side code.

 * Synchronous Interface

```java
package com.example.foo.client;                      |  package com.example.foo.server;
                                                     |  
import com.google.gwt.user.client.rpc.RemoteService; |  import com.google.gwt.user.server.rpc.RemoteServiceServlet;
                                                     |  import com.example.foo.client;
public interface MyService extends RemoteService {   |  
  public String myMethod(String s);                  |  
}                                                    |  public class MyServiceImpl
                                                     |      extends RemoteServiceServlet implements MyService {
                                                     |  
                                                     |    public String myMethod(String s) {
                                                     |      // Do something interesting with 's' here on the server.
                                                     |      return s;
                                                     |    }
                                                     |  }
```

> **Tip**: It is not possible to call this version of the RPC directly from the client. You must create an asynchronous interface to all your services as shown below.

 * Asynchronous Interfaces
 
```java
package com.example.foo.client;

interface MyServiceAsync {
  public void myMethod(String s, AsyncCallback<String> callback);
}
```


![](http://www.gwtproject.org/doc/latest/images/AnatomyOfServices.png)

----

GWT compiler depends on these **naming standards** in order to generate the proper code to implement RPC.

 * Interfaces MyService, MyServiceAsync must be in the same package.
 * Each method in the synchronous service interface must have a corresponding method in the asynchronous service interface with an extra [AsyncCallback](http://www.gwtproject.org/javadoc/latest/com/google/gwt/user/client/rpc/AsyncCallback.html) parameter as the last argument.

> GWT compiler compiles/translates your client-side code into JavaScript. server-side code is as it is.

#### [Organizing Projects](http://www.gwtproject.org/doc/latest/DevGuideOrganizingProjects.html)

```
com.example.foo « project root package contains one or more module XML files definitions.
    - <module>.gwt.xml
    - MyModuleGWT.gwt.xml « contains <entry-point class="" />
com.example.foo.client
    - interface MyService extends RemoteService
    - interface MyServiceAsync
com.example.foo.server
    - class MyServiceImpl extends RemoteServiceServlet implements MyService
com.example.foo.public « Static resources that are loaded programmatically by GWT code
    - Calendar.css
    - HostFile.html « This HTML page is referred to as a host page from the GWT application’s point of view.
```
[Spring GWT Project Structure](https://stackoverflow.com/q/6026218/5081877)

----

#### [Deploying](http://www.gwtproject.org/doc/latest/DevGuideDeploying.html)

> `HostFile.html` with [nocache](https://stackoverflow.com/questions/49547/how-do-we-control-web-page-caching-across-all-browsers)
```hhtml
<html>
  <head>
    <META HTTP-EQUIV="PRAGMA" CONTENT="NO-CACHE">
    <link rel="stylesheet" href="Calendar.css">
  </head>
  <body>
   
    <!-- This script tag is what actually loads the GWT module.  The 'nocache.js' file -->
    <script language="javascript" src="com.example.foo/MyModuleGWT.nocache.js"></script>
    
    <!-- Include a history iframe to enable full GWT history support -->
    <iframe src="javascript:''" id="myExtFrame" style="width:0;height:0;border:0"></iframe>
    
  </body>
</html>
```

> Server architecture Services: `com.example.foo.server::MyServiceImpl`

Every service implementation is ultimately a servlet, but rather than extending HttpServlet, it extends RemoteServiceServlet instead. RemoteServiceServlet automatically handles **serialization of the data being passed between the client and the server** and invoking the intended method in your service implementation.

To automatically load your service implementation, configure your servlet in your `web.xml`. Configure Tomcat GWT services in `web.xml` and `url-pattern` to GWT module services
```xml
<web-app> <!-- web.xml -->
    <display-name>GWT Application</display-name>
    
    <!-- GWT Servlets -->
    <servlet> <servlet-name>gwtRPCCall1</servlet-name>
              <servlet-class>com.example.foo.server.MyServiceImpl</servlet-class>
    </servlet>
    <servlet-mapping> <servlet-name>gwtRPCCall1</servlet-name>
                      <!-- /module.gwt.xml/module.gwt.xml servlet path -->
                      <url-pattern>/com.example.foo.MyModuleGWT/firstService</url-pattern>
    </servlet-mapping>
<web-app>

<!-- MyModuleGWT.gwt.xml -->
<module rename-to="com.example.foo.MyModuleGWT">
  <inherits name="com.example.foo.MyModule2" />
  <set-property name="user.agent" value="ie6" />
  <set-property name="locale" value="default" />
  
  <inherits name='com.google.gwt.user.User' />
  
  <entry-point class='com.example.foo.client.MyService' />
  
  <servlet path="/gwtRPCCall1"    class="com.example.foo.server.MyServiceImpl" />
</module>
```



War Application generated `index.html`
```html
<html>
    <head>
        <meta http-equiv="refresh" content="0; URL=com.example.foo.MyModuleGWT/HostFile.html">
        <title>Calender</title>
    </head>
    <body></body>
</html>
```

----

#### [Compiling and Debugging](http://www.gwtproject.org/doc/latest/DevGuideCompilingAndDebugging.html)

![](http://www.gwtproject.org/doc/latest/images/DevModeTypical.jpg)

GWT deploy Structure:
```
target/gwt
/deploy/com.example.foo.MyModuleGWT
    /rpcPolicyManifest
        /manifests
            DC125F1F07D4729893ECA473FB3BC467.txt « contains service class and rpc path
            ****.txt
        manifest.txt
    /symbolMaps
        7F4C2AF1EF60FB7D614EC7AA8B08A994.symbolMap « # {0} { 'user.agent' : 'ie' }
        F1B4C2AF35184E8AC4E933DC8EC3F1C8.symbolMap « # {1} { 'user.agent' : 'safari' }
        FA85B8D05796814B52435A0DC027197B.symbolMap « # {2} { 'user.agent' : 'gecko1_8' }
/work/com.example.foo.MyModuleGWT
    /compiler
        permutation-0.js « {0}IE related js, same for safari{1}, and gecko1_8{2}
-----
manifest.txt
    # Module com.example.foo.MyModuleGWT
    # RPC service class, partial path of RPC policy file
    com.example.foo.server.MyServiceImpl, 885ECB0F68A4CFF1B69C78174C5390D8.gwt.rpc
    *****
    
DC125F1F07D4729893ECA473FB3BC467.txt
    serviceClass: com.example.foo.server.MyServiceImpl
    path: 885ECB0F68A4CFF1B69C78174C5390D8.gwt.rpc
```


> Native sample code with [GWT](http://www.gwtproject.org/javadoc/latest/com/google/gwt/core/client/GWT.html).getModuleBaseURL() : returns `http://localhost:8080/HostedAppNme/com.example.foo` boot file of GWT application `http://localhost:8080/HostedAppNme/com.example.foo/MyModuleGWT.nocache.js`

Following function get used when RPC call completes its task. on AJAX.Success(...) `{ RPCCallonSucess.generateURL(...); }` form this after completing the request it generates a download request form the client automatically.
```java
class RPCCallonSucess {
    public static native void openLink(String url) 
    /*-{ var frm = $doc.getElementById('myExtFrame');frm.src = url;}-*/;
    
    public static void generateDownloadRequest(int clientId) {
        Map params = new HashMap();
        params.put("clientId", new Integer(clientId));
        openLink(generateURL(GWT.getModuleBaseURL() + STANDARD_SERVLET, params), "download", "");
    }
    
    private static String generateURL(String baseURL, Map params) {
        String uRL = baseURL+"?";
        for (Iterator iterator = params.entrySet().iterator(); iterator.hasNext();){
            Entry entry = (Entry) iterator.next();
            uRL += entry.getKey() + "=" + entry.getValue()+"&";
        }
        return uRL;
    }
}
```

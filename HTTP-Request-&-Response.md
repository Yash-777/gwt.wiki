#### [Handling CORS requests](https://cloud.google.com/functions/docs/writing/http#handling_cors_requests)

CORS consists of two requests:

A **preflight OPTIONS** request.
A main request that follows the OPTIONS request.
The preflight request contains headers indicating which method (`Access-Control-Request-Method`) and which additional headers (`Access-Control-Request-Headers`) will be sent in the main request, as well as the origin of the main request (`Origin`).

To handle a preflight request, you must set the appropriate `Access-Control-Allow-*` headers to match the requests you want to accept:

 * Java [setAccessControlHeaders(HttpServletResponse response)](https://github.com/Yash-777/AngularSpringProject/blob/master/src/main/java/com/github/controllers/LoginCheckController.java)
 * AngularJS, $http documentation. [Stackpost](https://stackoverflow.com/a/42547788/5081877)

-----

#### HTTP / 2’s [server push feature and working mechanism](https://medium.com/@zynpsnltrk/http-2-with-server-push-5e1f365ab449) <sup>[wiki](https://en.wikipedia.org/wiki/Push_technology)</sup>

![](https://miro.medium.com/max/1279/1*ht29AQe7WFN2brulyPWuKg.jpeg)




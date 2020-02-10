# Route
Route defines the URL pattern and handler information. All the configured routes of an application stored in RouteTable and will be used by the routing engine to determine the appropriate handler class or file for an incoming request.
# Routing in ASP.NET Web Form
In the ASP.NET Web Forms application, every URL must match with a specific “.aspx” file. For example, a URL http://domain/page.aspx must match with the file page.aspx. In the ASP.NET Web Forms application, URL routing can be done using **RouteTable**. To implement routing in ASP.NET Web Form we need to add route entries in RouteTable.
Following is the example code to add route entries in the RouteTable.
`void Application_Start(object sender, EventArgs e)`<br />
`{`<br/>
`    RouteTable.Routes.MapPageRoute(`<br/>
`        "CustomerMaster",`<br/>
`        "customer",`<br/>
`        "~/customer.aspx"`<br/>
`    );`<br/>
`}`<br/>

Once we added above code into the Application_Start event, enter “http://domain/customer” url in web browser & application will redirect to “http://domain/customer.aspx” page.
# Routing in ASP.NET MVC
ASP.NET MVC applicarion also uses the same RouteTable to implement the routing. There are multiple ways to implement URL routing, using RouteConfig or using attribute based routing.
## RouteConfig
In ASP.NET MVC application there is App_Start folder inside that we can find RouteConfig.cs file which will contain all routing configuration details. Every MVC application must configure (register) at least one route, which is configured by the MVC framework by default & we can register the new routes. Following is the default **RouteConfig** created by the MVC application.
<img src="https://zybgsq.by.files.1drv.com/y4mylKAAeLImH0VmFIz4UsrGLQNmupYQj4yVbukqyZ8seCjKLgyH2dwFzSxW6Q6P9dye5pF8QUhykSK0yauWdI28W-AXbWOqjVvRN2gOFJrRGvKBVAnrNtcNoiwJWGwug9lm0Vha-le1CkX2nrVHyNwOjYvpKXSpcKmP13dngWVAJv7tddyJ31CLi71IsI10IUxJ1m0JGZBvxLgIVDoxqf1gQ?width=1024&height=500&cropmode=none" width="100%" height="200" />
As we can see in the above image, the route is configured using the MapRoute() extension method of RouteCollection(RouteCollection is actually a property of RouteTable class), where the name is "Default", url pattern is "{controller}/{action}/{id}" and defaults parameter for a controller, action method and id parameter. The entry of This default specifies which controller, action method or value of id parameter should be used if they do not exist in the incoming request URL. <br/>
In the same way, we can configure other routes using MapRoute methodsof RouteCollection. 



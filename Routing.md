# Route
Route defines the URL pattern and handler information. All the configured routes of an application stored in RouteTable and will be used by the routing engine to determine the appropriate handler class or file for an incoming request. Basically, Routing is a pattern matching system that monitor the incoming request and figure out what to do with that request.
# Routing in ASP.NET Web Form
In the ASP.NET Web Forms application, every URL must match with a specific “.aspx” file. For example, a URL http://domain/page.aspx must match with the file page.aspx. In the ASP.NET Web Forms application, URL routing can be done using **RouteTable**. To implement routing in ASP.NET Web Form we need to add route entries in RouteTable.
Following is the example code to add route entries in the RouteTable.<br />

```C#
void Application_Start(object sender, EventArgs e)
{
    RouteTable.Routes.MapPageRoute(
        "CustomerMaster",
        "customer",
        "~/customer.aspx"
    );
}
```
Once we added above code into the Application_Start event, enter “http://domain/customer” url in web browser & application will redirect to “http://domain/customer.aspx” page.
# Routing in ASP.NET MVC
ASP.NET MVC applicarion also uses the same RouteTable to implement the routing. There are multiple ways to implement URL routing, using convention-based or attribute based routing.
## Convention-based routing
In ASP.NET MVC application there is App_Start folder inside that we can find RouteConfig.cs file which will contain all routing configuration details. Every MVC application must configure (register) at least one route, which is configured by the MVC framework by default & we can register the new routes. Following is the default RouteConfig created y the MVC application.<br />
```C#
public class RouteConfig
{
    public static void RegisterRoutes(RouteCollection routes)
    {
        // Route to Ignore
        routes.IgnoreRoute("{resource}.axd/{*pathInfo}"); 

        // Default Route  
        routes.MapRoute(
            name: "Default", // Route Name
            url: "{controller}/{action}/{id}", // URL pattern
            defaults: new { controller = "Home", action = "Index", id = UrlParameter.Optional } // Defaults for Route
        );
    }
}
```
As we can see in the above code, the route is configured using the MapRoute() extension method of RouteCollection (`RouteCollection is actually a property of RouteTable class.`), where the name is "Default", url pattern is "{controller}/{action}/{id}" and defaults parameter for a controller, action method and id parameter. The entry of This default specifies which controller, action method or value of id parameter should be used if they do not exist in the incoming request URL. <br />
In the same way, we can configure other routes using MapRoute method of RouteCollection. For example, in repository (Routing-Example) we have a Customer controller with Index action which displays a list of customers, so the current URL to access the customer list is `Customer/Index`. Now if we want to view the customer list with the URL `Customer/List` then we need to add the following code in RouteConfig.
```c#
routes.MapRoute(
    name: "CustomerIndex",
    url: "Customer/List",
    defaults: new { controller = "Customer", action = "Index", id = UrlParameter.Optional }
);
```
Once we add the above code in RouteConfig file the following two different URL’s will be mapped to the customer list:<br />
| URL | Controller | Action |
| --- | --- | --- |
| http://localhost/Customer | Customer | Index |
| http://localhost/Customer/Index | Customer |Index |
| http://localhost/Customer/List | Customer | Index |

## Attribute Routing
ASP.NET MVC5 support a new type of routing, called attribute routing. In this type of routing, attributes are used to define the routes. There are two types of attribute routing:
- Controller level
- Action level
<p>Before using attribute routing we need to enable it. To enable attribute routing we need to add `routes.MapMvcAttributeRoutes()` method within RegisterRoutes() method of RouteConfig.cs file.</p>

### Controller level attribute routing
We can define routes at the controller level which apply to all actions within the controller unless a specific route is added to an action. For example, in a repository (Routing-Example) we have a Customer controller with Index action which displays a list of customers, so the current url to access the customer list is “Customer/Index”. Now if we add following attributes on the controller then the URL  to access will be “Customers/Index”.<br />
```C# 
[RoutePrefix("Customers")]
[Route("{action}")]
public class CustomerController: Controller
{
```
We can also define attribute routing for a controller that belongs to an area by using the RouteArea attribute. For example, in a repository (Routing-Example) if we add the attribute `[RouteArea("Master")]` on top of the Customer controller then that controller will belong to the area “Master”. <br />
When we define attribute routing for all controllers with in an area, we can safely remove the AreaRegistration class for that area.

### Action level attribute routing
Similar to controller level we can define route at action level which will apply to a specific action within the controller. For example in a repository(Routing-Example) under controller “Customer” we have an action method “Update” to update customer information. We will add following attributes on top of the “Update” action method.
```C#
[Route("EditCustomer/{id:int}")]
[Route("Customer/Edit/{id:int}")]
```
Once we add attributes on top of the action method following URL patterns will redirect to the “Update” action method instead of URL `Customer\Update`
| URL | Controller | Action |
| --- | --- | --- |
| http://localhost/Customer/Edit/1 | Customer | Update |
| http://localhost/EditCustomer/1 | Customer | Update |

Based on java servlets. Packages : cades.icar.rest.servlet and cades.icar.rest.resource.

The developer extends the cades.icar.rest.resource.RestResource class, that includes the following methods (corresponding to HTTP methods commonly used by REST):

* String onGet(String operation, RequestContext ctx)
* String onPost(String operation, RequestContext ctx)
* String onPut(String operation, RequestContext ctx)
* String onDelete(String operation, RequestContext ctx)

Example:

_package cades.icar.rest.sample;_

_import cades.icar.rest.resource.RestResource;_
_import cades.icar.rest.servlet.RequestContext;_

_public class DisplayNameResource extends RestResource {_

	_public DisplayNameResource(String name) {_
		_super(name);_
		_setContentType("text/html");_
	_}_

	_/**_
	 _* HTTP GET method_
	 _* URL may end with /<name> or provide HTTP parameter name=<name>_
	 _*/_
	_@Override_
	_public String onGet(String operation, RequestContext ctx) {_
		_String name = ctx.getServletRequest().getParameter("name");_
		_if(name == null) name = operation;_
		_return (name != null && name.length()>=1_
			_? "Hello, " + name_
			_: "What's your name ?");_
	_}_

	_@Override_
	_public String onPost(String operation, RequestContext ctx) {_
		_return onGet(operation, ctx);_
	_}_
_}_

Then, the extended class is registered in the ResourceRegistry : it may be done by extending the cades.icar.rest.servlet.SimpleRestServlet class and overloading the initRestResources(ResourceRegistry registry) method (see below):

_package cades.icar.rest.sample;_

_import cades.icar.rest.resource.ResourceRegistry;_
_import cades.icar.rest.servlet.SimpleRestServlet;_

_/**_
 _* Servlet implementation class DemoRestServlet_
 _*/_
_public class DemoRestServlet extends SimpleRestServlet {_
	_private static final long serialVersionUID = 1L;_

	_@Override_
	_public void initRestResources(ResourceRegistry registry) {_
		_// Provide resource handler for "/demo/greetings"_
		_registry.registerResource("demo",_
			_new DisplayNameResource("greetings"));_
	_}_
_}_

The so-overloaded servlet may then be declared in WEB-INF/web.xml, as for any webapp, for example as follows:

_  <servlet>_
    _<description></description>_
    _<display-name>DemoRestServlet</display-name>_
    _<servlet-name>DemoRestServlet</servlet-name>_
    _<servlet-class>cades.icar.rest.sample.DemoRestServlet</servlet-class>_
  _</servlet>_
  _<servlet-mapping>_
    _<servlet-name>DemoRestServlet</servlet-name>_
    _<url-pattern>/*</url-pattern>_
  _</servlet-mapping>_

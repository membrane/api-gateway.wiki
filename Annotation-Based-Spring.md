You can use auto-wiring for your spring services, including your custom serviceProxy interceptors. This is not membrane-specific, it's standard spring functionality.

## In version 4

To do so just modify the _proxies.xml_ file. The _&lt;spring:beans&gt;_ tag needs the following additional attribute:

    xmlns:context="http://www.springframework.org/schema/context"

And in `xsi:schemaLocation` you need to append:

    http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd

Then add these tags:

    <context:annotation-config/>
    <context:component-scan base-package="org.myname.mybasepackage"/>

Now you can annotate your services with @Service and inject dependencies with @Resource as usual.
Don't define the beans in _proxies.xml_ anymore.


## In version 3.5

To do so just modify the _monitor-beans.xml_ file. The _&lt;spring:beans&gt;_ tag needs the following additional attribute:

    xmlns:context="http://www.springframework.org/schema/context"

And in `xsi:schemaLocation` you need to append:

    http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd

Then add these tags:

    <context:annotation-config/>
    <context:component-scan base-package="org.myname.mybasepackage"/>

Now you can annotate your services with @Service and inject dependencies with @Resource as usual.
Don't define the beans in _monitor-beans.xml_ anymore.

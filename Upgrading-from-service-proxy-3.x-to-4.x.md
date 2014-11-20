This is for developers who are looking to upgrade their service-proxy library dependency from version 3.x to the 4.x branch. 

#### Updating Maven Dependency

Version 3:
>     <groupId>com.predic8</groupId>
>     <artifactId>membrane-esb-core</artifactId>
>     <version>3.5.8</version>

Version 4:
>     <groupId>org.membrane-soa.service-proxy</groupId>
>     <artifactId>service-proxy-core</artifactId>
>     <version>4.0.2</version>

The library is still not in Maven Central. Either use one distributed in the membrane-soa repo http://repository.membrane-soa.org/content/repositories/releases
http://repository.membrane-soa.org/content/repositories/snapshots
or get the source and build the latest.

#### Updating Code

This is a list of things I have come across that have change.

###### Simple syntax replacements
* `Response.interalServerError()` => `internalServerError` (fixed typo)
* `AbstractHttpHandler.getRemoteAddress()` => `getLocalAddress` (renamed method)

###### Custom interceptor XML tags with attributes
In v3 it was possible to create your own tags instead of <interceptor refid="myInterceptor"/> you could do <myInterceptor some-attribute="value"/>
It was done by annotating the interceptor class with `@com.predic8.membrane.core.config.ElementName` now need ??? and overriding AbstractInterceptor.parseAttributes()
Built-in interceptors now use the @MCElement(name="myInterceptor") annotation, and inject attributes with a @MCAttribute setter. I have not succeeded with this yet and so far no one seems to know see https://groups.google.com/forum/?hl=en#!topic/membrane-monitor/MwePo_6zryQ



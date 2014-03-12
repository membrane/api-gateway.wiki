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

* `Response.interalServerError()` => `internalServerError` (fixed typo)
* `AbstractHttpHandler.getRemoteAddress()` => `getLocalAddress` (renamed method)
* Custom interceptors (that implement membrane's `Interceptor` or extend `AbstractInterceptor` that previously had an annotation `@com.predic8.membrane.core.config.ElementName` now need ??? (TODO)
* AbstractInterceptor.parseAttributes() => ??? (TODO)


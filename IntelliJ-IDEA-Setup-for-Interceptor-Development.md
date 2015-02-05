This is one possible way of setting up IntelliJ IDEA to develop and test your own custom [interceptor](Interceptors). Feel free to replace it with another howto if you know of a better way.

This guide is updated for version 4. (It was originally written for the 3.5 branch, but that's not supported anymore. You'd run into troubles with getting dependencies. If you need it, check the GitHub history of this guide.)

Prerequisites: 
* IntelliJ IDEA (I did it with version 11 through 14) and you need Ultimate for the Jetty integration
* Apache Maven (2, 3)
* Basic knowledge on these technologies.

Advantages:
* Hot deployment: code changes become active when compiling in the IDE. No re-deployment of a war file is needed.
* Supports a maven multi-module project

Drawbacks:
* Setup is hacky (configuring target class path)
* Our own maven dependencies need manual copying to lib folder
* Not for development of membrane-esb itself. That code is loaded from a jar.


# Create a new Maven project in IDEA for your Interceptor.

    mvn -DgroupId=org.mycompany.membraneesb.myinterceptor -DartifactId=myinterceptor

Open the project.

Add this maven dependency (update version number in case this howto is outdated):

        <dependency>
            <groupId>org.membrane-soa.service-proxy</groupId>
            <artifactId>service-proxy-core</artifactId>
            <version>4.0.18</version>
            <scope>provided</scope>
        </dependency>

As of 4.0.19 the dependency should be available from Maven Central. If your version is not available, get it (from GitHub checkout) and install locally with mvn install.

Re-import, make sure it's there now.

Create a new Interceptor class (very basic, it's not the scope of this document):

    package org.mycompany.membraneesb.myinterceptor;
    import com.predic8.membrane.core.exchange.Exchange;
    import com.predic8.membrane.core.http.HeaderField;
    import com.predic8.membrane.core.interceptor.*;
    public class MyInterceptor extends AbstractInterceptor {
        @Override
        public Outcome handleRequest(Exchange exc) throws Exception {
            System.out.println("MyInterceptor invoked.");
            return Outcome.CONTINUE;
        }
    }

This should compile now. You could now mvn install to get a jar of your interceptor, and deploy it to a binary installation of membrane-service-proxy, and activate it in proxies.xml. But it's not a convenient method for development to re-deploy a jar and restart membrane for each code change.


# Get or build the membrane-service-proxy war

Some versions have a _war_ ready made for you: http://repository.membrane-soa.org/content/repositories/releases/org/membrane-soa/service-proxy/service-proxy-war/ there is one for 4.0.18 right now.

To build one yourself:
You can get the latest sources from [github](https://github.com/membrane/service-proxy) and build the war yourself.

To build the war from the checked out sources go to the folder and build with maven:

    cd /some/path
    git clone https://github.com/membrane/service-proxy.git
    cd service-proxy
    mvn install -Dmaven.test.skip=true

If you're using JDK8, that won't work as of this writing. The error reads: Detected JDK Version: 1.8.0-20 is not in the allowed range [1.7,1.8).
Install a JDK7 as a secondary JDK, and run (for Windows, adapt as needed):

    path=C:\Program Files\Java\jdk1.7.0_67\bin;%PATH%
    set JAVA_HOME="C:\Program Files\Java\jdk1.7.0_67"

Then in war/target you find the war, eg service-proxy-war-4.0.18.war (or with SNAPSHOT).

Extract the war to a folder on your disk (rename it to .zip, or directly extract with 7zip). I extracted it to c:\tmp\service-proxy-war-4.0.18 and it contains the folders META-INF and WEB-INF. Go to the folder WEB-INF. Unless you use [Annotation-based Spring](Annotation Based Spring) add your interceptor to proxies.xml (that's common Spring stuff): 

    <spring:bean id="myInterceptor" class="org.mycompany.membraneesb.myinterceptor.MyInterceptor" />

Now activate it for your serviceProxy. For example like this (use your port number):

    <serviceProxy name="localhost" port="8888">
        <interceptor refid="myInterceptor" />
        <target host="www.google.com" />
    </serviceProxy>

The folder WEB-INF/lib contains the dependencies for the service-proxy. The folder WEB-INF/classes contains the compiled service-proxy code itself. We will configure IDEA to compile OUR code to that folder. And IDEA will clear that folder, thus we need to move it. Create a zip file of the 'com' folder within and rename it to .jar (for example membrane-service-proxy-classes.jar), then move it to the lib folder. 

# Back to IDEA

Configure _File, Project Structure, Modules_ your module in the _Paths_ tab for the _Compiler output_ to use the _Output path_: C:\tmp\service-proxy-war-4.0.18\WEB-INF\classes

If you're using a maven multi-module project (as I do) then you need to configure ALL modules to compile to that path, directly. It is not enough to tell on the _File, Project Structure, Project_ page to use that as the _Project compiler output_ path because each module would compile to a subfolder. Also, because the compilation of each module first clears the output path and thus wipes out the classes of the others, you need to configure _Settings, Compiler_, and remove the checkbox "Clear output directory on rebuild". 

Note that on mvn re-import IDEA resets the Module's compiler output path to the defaults, and you have to set it again. Maybe it's a bug in IDEA. It happened in all IDEA versions (11 to 14). This happened to me with multi-module, not sure if it happens with a single module too.

Make sure compiling actually fills the folder with your class files. If you make fundamental changes, such as moving classes in your code, then clear the folder manually... otherwise you end up with two classes with the same name, etc. (As I said, this part is a bit hacky).

 
# Jetty

(I assume that Tomcat and others would work too.)

[Download jetty ](http://download.eclipse.org/jetty/) (I chose version 9.2.7, (previously 8.1.7)) and extract it on your disk (I put it in C:\Program Files (x86)\jetty-distribution-9.2.7.v20150116).

Edit etc/jetty-http.xml to modify the jetty.port variable (there is just one). (In previous Jetty versions this variable was in jetty.xml.) I changed my port to 8888, but you can also keep the default if it's free for sure.

Go back to IDEA and set up a new runconfig for "Jetty Server" here is a screenshot http://stackoverflow.com/questions/15654476/how-can-i-start-jetty-from-intellij-on-windows

Choose local (not remote). Name it "MyInterceptor", click "Configure ..." and select the "Jetty Home" path (for me that is c:\Program Files (x86)\jetty-distribution-9.2.7.v20150116). Keep the default checkboxes (what is on and what not) unless you know better. At the checkbox "Start browser" you may again have to change the port number. 
In the tab "Deployment" add a new one, and choose the folder where you have placed membrane-service-proxy (C:\tmp\service-proxy-war-4.0.18). Activate the checkbox "Use custom context root" with value "/".
(I had some troubles with 2 profiles active, one for Jetty 8 and one for Jetty 9. You'll probably figure it out... I succeeded by deleting one and starting over.)

I believe that's all.

If you don't have Jetty as an option then go to File, Other Settings, Configure Plugins, Next, Next, then choose Jetty, then go to the end.

# Running it

Now run that Jetty runconfig in Debug mode. Set a break point in your interceptor, and see what happens when your browser goes to http://localhost:8888/

For simple code changes you can just click compile in IDEA and fire another request. Otherwise click the Stop and Start button, it only takes a few seconds.

# Your Maven dependencies

As said initially, your maven dependencies won't automatically be placed in the WEB-INF/lib folder. (Maybe someone can replace this solution by a fully automatic one, using a Maven goal or some script or so.) 
In your root pom.xml paste this profile:

    <profiles>
        <profile>
            <!--
             this creates a target/lib folder and places all the jar files from maven dependencies there.
             just enable in IDEA the maven Profiles/qa, then run the Lifecycle 'install' for the main
             project. Then copy the jars to WEB-INF\lib.
            -->
            <id>qa</id>
            <build>
                <plugins>
                    <plugin>
                        <artifactId>maven-dependency-plugin</artifactId>
                        <executions>
                            <execution>
                                <phase>install</phase>
                                <goals>
                                    <goal>copy-dependencies</goal>
                                </goals>
                                <configuration>
                                    <outputDirectory>${project.build.directory}/lib</outputDirectory>
                                </configuration>
                            </execution>
                        </executions>
                    </plugin>
                </plugins>
            </build>
        </profile>
    </profiles>

Make sure to only copy those jars that are not membrane-service-proxy dependencies already. For example my project uses Spring also, and I only copy those Spring libraries that membrane-service-proxy doesn't have already. (Also, even though Membrane still uses Spring 3.0.2, it plays nicely with my spring-jdbc-3.1.1.RELEASE.jar and spring-tx-3.1.1.RELEASE.jar so far.)
For maven multi-module projects you have to check each module's target/lib folder. Or else create one module called _runtime_ with packaging type pom and include the other modules. Then run just that with qa profile install and get all the jars from its target/lib folder.
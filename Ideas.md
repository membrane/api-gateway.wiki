This is just a pool of ideas for the Membrane Service Proxy project. Feel free to add yours or to comment on others.

# Protection against SQLInjection

Include patterns to check the parameter against 

## @Flow Annotation ##

Instead of unsing setFlow(Flow.REQUEST); inside an interceptor we could use a @Flow(Flow.REQUEST) annotation.
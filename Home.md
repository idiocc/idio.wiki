Idio's based off Goa, but its middleware updates the context and application, so that the types are extended.


<strong><a name="type-context">`Context`</a> extends <a href="https://github.com/idiocc/goa/wiki/Context#type-context" title="The context object for each request."><code>_goa.Context</code></a></strong>: The extension to the standard Goa context with properties set by middleware.


|        Name        |                                                                    Type                                                                     |                         Description                          |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| __constructor__    | <em>new () => <a href="#type-context" title="The extension to the standard Goa context with properties set by middleware.">Context</a></em> | Constructor method.                                          |
| __session__        | <em><a href="Session#type-session" title="The session instance accessible via Goa's context.">Session</a></em>                              | The session object for updating, if `session` was installed. |
| __sessionOptions__ | <em><a href="Session#type-sessionconfig" title="Configuration for the session middleware.">SessionConfig</a></em>                           | The options used to create the session middleware.           |
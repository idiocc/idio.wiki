Idio's based off Goa, but its middleware updates the context and application, so that the types are extended.


<strong><a name="type-application">`Application`</a> extends <a href="https://github.com/idiocc/goa/wiki/Application#type-application" title="The application interface."><code>_goa.Application</code></a></strong>: The application with some additions.


|      Name       |                                                                Type                                                                |                      Description                       |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| __constructor__ | <em>new () => <a href="#type-application" title="The application with some additions.">Application</a></em>                        | Constructor method.                                    |
| __context__     | <em><a href="#type-context" title="The extension to the standard Goa context with properties set by middleware.">!Context</a></em> | The context object for each request.                   |
| __destroy__     | <em>() => !Promise&lt;void&gt;</em>                                                                                                | Terminate all active connections and close the server. |


<strong><a name="type-context">`Context`</a> extends <a href="https://github.com/idiocc/goa/wiki/Context#type-context" title="The context object for each request."><code>_goa.Context</code></a></strong>: The extension to the standard Goa context with properties set by middleware.


|        Name        |                                                                    Type                                                                     |                         Description                          | Initial |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ | ------- |
| __constructor__    | <em>new () => <a href="#type-context" title="The extension to the standard Goa context with properties set by middleware.">Context</a></em> | Constructor method.                                          | -       |
| __session__        | <em><a href="Session#type-session" title="The session instance accessible via Goa's context.">?Session</a></em>                             | The session object for updating, if `session` was installed. | `null`  |
| __sessionOptions__ | <em><a href="Session#type-sessionconfig" title="Configuration for the session middleware.">?SessionConfig</a></em>                          | The options used to create the session middleware.           | `null`  |
| __compress__       | <em>?boolean</em>                                                                                                                           | A flag added by `koa-compress` middleware.                   | `null`  |


## <code><ins>Middleware</ins>(</code><sub><br/>&nbsp;&nbsp;`ctx: !Context,`<br/>&nbsp;&nbsp;`next=: !Function,`<br/></sub><code>): <i>(!Promise|void)</i></code>
The function to handle requests which can be installed with the `.use` method.

 - <kbd><strong>ctx*</strong></kbd> <em><code><a href="#type-context" title="The extension to the standard Goa context with properties set by middleware.">!Context</a></code></em>: The context.
 - <kbd>next</kbd> <em>`!Function`</em> (optional): The callback.
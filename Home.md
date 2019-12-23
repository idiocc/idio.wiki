Idio's based off Goa, but its middleware updates the context and application, so that the types are extended.


<strong><a name="type-application">`Application`</a> extends <a href="https://github.com/idiocc/goa/wiki/Application#type-application" title="The application interface."><code>_goa.Application</code></a></strong>: The application with some additions.


|      Name       |                                                                                                                                         Type                                                                                                                                         |                              Description                               | Initial |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------- | ------- |
| __constructor__ | <em>new () => <a href="#type-application" title="The application with some additions.">Application</a></em>                                                                                                                                                                          | Constructor method.                                                    | -       |
| __context__     | <em><a href="#type-context" title="The extension to the standard Goa context with properties set by middleware.">!Context</a></em>                                                                                                                                                   | The context object for each request.                                   | -       |
| __middleware__  | <em>!Array&lt;<a href="#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>&gt;</em>                                                                                              | The array with middleware used on the server.                          | `[]`    |
| __destroy__     | <em>() => !Promise&lt;void&gt;</em>                                                                                                                                                                                                                                                  | Terminate all active connections and close the server.                 | -       |
| __use__         | <em>(middleware: <a href="#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>) => <a href="#type-application" title="The application with some additions.">!Application</a></em> | Use the given middleware `fn`. Old-style middleware will be converted. | -       |


<strong><a name="type-context">`Context`</a> extends <a href="https://github.com/idiocc/goa/wiki/Context#type-context" title="The context object for each request."><code>_goa.Context</code></a></strong>: The extension to the standard Goa context with properties set by middleware.


|         Name          |                                                                    Type                                                                     |                                                    Description                                                     | Initial |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ | ------- |
| __constructor__       | <em>new () => <a href="#type-context" title="The extension to the standard Goa context with properties set by middleware.">Context</a></em> | Constructor method.                                                                                                | -       |
| __session__           | <em>(<a href="Session#type-session" title="The session instance accessible via Goa's context.">!Session</a> \| undefined)</em>              | The session object for updating, if `session` was installed. Set the `ctx.session` to null to destroy the session. | -       |
| __sessionOptions__    | <em>(<a href="Session#type-sessionconfig" title="Configuration for the session middleware.">!SessionConfig</a> \| undefined)</em>           | The options used to create the session middleware. Deep cloned for each request.                                   | -       |
| __compress__          | <em>?boolean</em>                                                                                                                           | A flag that can be added to explicitly set whether the response should be compressed by the `compress` middleware. | `null`  |
| ___matchedRoute__     | <em>?string</em>                                                                                                                            | When middleware was invoked by the router, this will set the url, e.g., `user/:id`.                                | `null`  |
| ___matchedRouteName__ | <em>?string</em>                                                                                                                            | When middleware was invoked by the router, this will set the route name if the route was created with a name.      | `null`  |
| __params__            | <em>?Object</em>                                                                                                                            | The parameters extracted from the router.                                                                          | `null`  |
| __router__            | <em><a href="https://github.com/idiocc/goa-router/wiki/Home#type-router" title="Router For Goa Apps.">?_goa.Router</a></em>                 | An instance of the router if the middleware was invoked via it.                                                    | `null`  |


## <code><ins>Middleware</ins>(</code><sub><br/>&nbsp;&nbsp;`ctx: !Context,`<br/>&nbsp;&nbsp;`next=: !Function,`<br/></sub><code>): <i>(!Promise|void)</i></code>
The function to handle requests which can be installed with the `.use` method.

 - <kbd><strong>ctx*</strong></kbd> <em><code><a href="#type-context" title="The extension to the standard Goa context with properties set by middleware.">!Context</a></code></em>: The context.
 - <kbd>next</kbd> <em>`!Function`</em> (optional): The callback.
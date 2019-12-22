<img src="https://raw.github.com/idiocc/core/master/images/session.svg?sanitize=true" align="left" height="100">

Session handles the cookies to implement state persistance with the browser. It's recommended to not use session for all routes by default, but extract it via the _Idio_ return and install it manually for each route that requires it.

---

## On This Page

<a name="table-of-contents"></a>

- [On This Page](#on-this-page)
- [Example](#example)
  * [`SessionOptions`](#type-sessionoptions)
  * [`SessionConfig`](#type-sessionconfig)
  * [`Session`](#type-session)

## Example

The example below configures session middleware, but does not use it (since `use` is not set to `true`). The session is passed to router manually before the actual routing middleware, so that the context will contain the `.session` property. When the session is not added to the router (`/info` path), the `ctx.session` does not exist.

```js
const { url, app, middleware: {
  session, // initialise but don't use everywhere
}, router } = await idio({
  session: {
    keys: ['key-a', 'key-b'],
    config: {
      httpOnly: true,
      key: 'example:sess',
    },
  },
})
router.use(async (ctx, next) => {
  console.log('#', ctx.method, ctx.path)
  await next()
})
app.use(router.routes())

router.get('/signin', session, (ctx) => {
  ctx.session.user = 'User'
  ctx.body = 'You\'ve signed in.'
})
router.get('/member', session, (ctx) => {
  ctx.body = 'You are: ' + ctx.session.user
})

// NOT using session
router.get('/info', (ctx) => {
  console.log('# Cookie:', ctx.cookies.get('example:sess'))
  if (ctx.session) {
    ctx.body = 'Are you user: ' + ctx.session.user
  } else ctx.body = 'You are not user.'
})
```

```sh
# GET /signin
. You've signed in.
. example:sess=eyJ1c2VyIjoiVXNlciIsIl9leHBpcmUiOjE1NzcwNzc4MjE0NDcsIl9tYXhBZ2UiOjg2NDAwMDAwfQ==
  path=/
  expires=Mon, 23 Dec 2019 05:10:21 GMT
  httponly
> example:sess.sig=Fg2zZBSuqzFcClsVdyystZa6rJM
  path=/
  expires=Mon, 23 Dec 2019 05:10:21 GMT
  httponly 

# GET /member
. You are: User 

# GET /info
# Cookie: eyJ1c2VyIjoiVXNlciIsIl9leHBpcmUiOjE1NzcwNzc4MjE0NDcsIl9tYXhBZ2UiOjg2NDAwMDAwfQ==
. You are not user.
```

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/0.svg]]
</a></p>

The options for _Idio_ contain the `keys` property which must be set.

__<a name="type-sessionoptions">`SessionOptions`</a>__: Options for the session.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
  <th>Default</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>keys*</strong></td>
  <td><em>!Array&lt;string&gt;</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   A set of keys to be installed in <code>app.keys</code>.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">use</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Use this middleware for every request.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">config</td>
  <td><em><a href="#type-sessionconfig" title="Configuration for the session middleware.">SessionConfig</a></em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The <code>koa-session</code> configuration.
  </td>
 </tr>
</table>

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/1.svg]]
</a></p>

Session configuration is from the <a href="https://github.com/idiocc/session#type-sessionconfig" title="Configuration for the session middleware.">`@goa/session`</a> page.

__<a name="type-sessionconfig">`SessionConfig`</a>__: Configuration for the session middleware.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
  <th>Default</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center">key</td>
  <td><em>string</em></td>
  <td rowSpan="3"><code>koa:sess</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The cookie key.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">maxAge</td>
  <td><em>(string | number)</em></td>
  <td rowSpan="3"><code>86400000</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   <code>maxAge</code> in ms with default of 1 day. Either a number or 'session'. <code>session</code> will result in a cookie that expires when session/browser is closed. Warning: If a session cookie is stolen, this cookie will never expire.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">overwrite</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>true</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Can overwrite or not.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">httpOnly</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>true</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   httpOnly or not.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">signed</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>true</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Signed or not.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">autoCommit</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>true</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Automatically commit headers.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">store</td>
  <td><em><a href="https://github.com/idiocc/session#type-externalstore" title="By implementing this class, the session can be recorded and retrieved from an external store (e.g., a database), instead of cookies.">ExternalStore</a></em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   You can store the session content in external stores (Redis, MongoDB or other DBs) by passing an instance of a store with three methods (these need to be async functions).
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">externalKey</td>
  <td><em>{ get: function(<a href="https://github.com/idiocc/goa/wiki/Context#type-context" title="The context object for each request.">_goa.Context</a>): string, set: function(<a href="https://github.com/idiocc/goa/wiki/Context#type-context" title="The context object for each request.">_goa.Context</a>, string): void }</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   When using a store, the external key is recorded in cookies by default, but you can use <code>options.externalKey</code> to customize your own external key methods.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">ContextStore</td>
  <td colSpan="2"><em>new (arg0: <a href="https://github.com/idiocc/goa/wiki/Context#type-context" title="The context object for each request.">!_goa.Context</a>) => <a href="https://github.com/idiocc/session#type-externalstore" title="By implementing this class, the session can be recorded and retrieved from an external store (e.g., a database), instead of cookies.">ExternalStore</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td colSpan="2">
   If your session store requires data or utilities from context, <code>opts.ContextStore</code> can be used to set a constructor for the store that implements the <em>ExternalStore</em> interface.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">prefix</td>
  <td><em>string</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   If you want to add prefix for all external session id. It will not work if <code>options.genid(ctx)</code> present.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">rolling</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Force a session identifier cookie to be set on every response. The expiration is reset to the original maxAge, resetting the expiration countdown.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">renew</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Renew session when session is nearly expired, so we can always keep user logged in.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">valid</td>
  <td colSpan="2"><em>(ctx: <a href="https://github.com/idiocc/goa/wiki/Context#type-context" title="The context object for each request.">!_goa.Context</a>, sess: !Object) => boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td colSpan="2">
   The validation hook: valid session value before use it.<br/>
   <kbd><strong>ctx*</strong></kbd> <em><code><a href="https://github.com/idiocc/goa/wiki/Context#type-context" title="The context object for each request.">!_goa.Context</a></code></em>: The context.<br/>
   <kbd><strong>sess*</strong></kbd> <em><code>!Object</code></em>: The session to validate.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">beforeSave</td>
  <td colSpan="2"><em>(ctx: <a href="https://github.com/idiocc/goa/wiki/Context#type-context" title="The context object for each request.">!_goa.Context</a>, sess: <a href="https://github.com/idiocc/session#type-koasession" title="A private session model.">!KoaSession</a>) => boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td colSpan="2">
   The hook before save session.<br/>
   <kbd><strong>ctx*</strong></kbd> <em><code><a href="https://github.com/idiocc/goa/wiki/Context#type-context" title="The context object for each request.">!_goa.Context</a></code></em>: The context.<br/>
   <kbd><strong>sess*</strong></kbd> <em><code><a href="https://github.com/idiocc/session#type-koasession" title="A private session model.">!KoaSession</a></code></em>: The session.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">genid</td>
  <td colSpan="2"><em>(ctx: <a href="https://github.com/idiocc/goa/wiki/Context#type-context" title="The context object for each request.">!_goa.Context</a>) => string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td colSpan="2">
   The way of generating external session id.<br/>
   <kbd><strong>ctx*</strong></kbd> <em><code><a href="https://github.com/idiocc/goa/wiki/Context#type-context" title="The context object for each request.">!_goa.Context</a></code></em>: The context.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">encode</td>
  <td colSpan="2"><em>(sess: !Object) => string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td colSpan="2">
   Use options.encode and options.decode to customize your own encode/decode methods.<br/>
   <kbd><strong>sess*</strong></kbd> <em><code>!Object</code></em>: The session object to encode.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">decode</td>
  <td colSpan="2"><em>(sess: string) => !Object</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td colSpan="2">
   Use options.encode and options.decode to customize your own encode/decode methods.<br/>
   <kbd><strong>sess*</strong></kbd> <em><code>string</code></em>: The session object to decode.
  </td>
 </tr>
</table>

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/2.svg]]
</a></p>

Finally, the context will receive the session property when `session` was used.

__<a name="type-session">`Session`</a>__: The session instance accessible via Goa's context.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>isNew*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Returns true if the session is new.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>populated*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Populated flag, which is just a boolean alias of <code>.length</code>.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>maxAge*</strong></td>
  <td><em>(number | string)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Get/set cookie's maxAge.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>save*</strong></td>
  <td><em>() => void</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Save this session no matter whether it is populated.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>manuallyCommit*</strong></td>
  <td><em>() => !Promise&lt;void&gt;</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Session headers are auto committed by default. Use this if <code>autoCommit</code> is set to false.
  </td>
 </tr>
</table>

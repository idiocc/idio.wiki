There are smaller pieces of middleware that can come in handy.

__<a name="type-csrfcheckoptions">`CsrfCheckOptions`</a>__: Options for validating a csrf token.


| Name  |       Type       |                                                     Description                                                     | Default |
| ----- | ---------------- | ------------------------------------------------------------------------------------------------------------------- | ------- |
| use   | <em>boolean</em> | Use this middleware for every request.                                                                              | `false` |
| body  | <em>boolean</em> | Check for the presence of token in `ctx.request.body` (requires prior Form-Data middleware). Used in POST requests. | `true`  |
| query | <em>boolean</em> | Check for the presence of token in `ctx.query`. Can be used in GET requests.                                        | `true`  |

This is useful to assert on the existence of session, and that its `csrf` property matches the `csrf` parameter either from parsed request body, or query.

```js
const { app, router, middleware } = await createApp({
  session: {
    use: true,
    signed: false,
  },
  form: { none: true },
  csrfCheck: {},
})
router.get('/set', (ctx) => {
  ctx.session = {
    csrf: 'test',
    hello: 'world',
  }
  ctx.status = 204
})
router.post('/test', middleware.form, middleware.csrfCheck, (ctx) => {
  ctx.body = ctx.session.hello
})
app.use(router.routes())
```

__<a name="type-githuboptions">`GitHubOptions`</a> extends GithubOAuthConfig__: Options for GitHub OAuth.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>paths*</strong></td>
  <td><em>!Object&lt;string, ?string&gt;</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>

Instead of passing one path, multiple paths with different scopes could also be specified, e.g.,
```
paths: {
  '/github': null,
  '/github-email': 'user:email',
},
```
In this case, giving `redirectPath` is required as it will have to be the same one because _GitHub_ only allows one redirect path per `client_id`.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">session</td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   <code>PRIVATE</code> do not set this property! You'll need to configure <code>session</code> above <code>github</code> in the middleware config.
  </td>
 </tr>
</table>

GitHub middleware allows to authorise users with GitHub OAuth protocol. You need to make sure that the session middleware is setup first (even without `use: true` property) so that the security code can be set in cookies to prevent man-in-the-middle attack.

The middleware will be installed on the app automatically, without having to set up routes for it.

A number of GitHub middleware can be installed, if an array is passed. This is useful for different scopes.

```js
const { CLIENT_ID: client_id, CLIENT_SECRET: client_secret } = process.env

const { url, app, middleware: { session }, router } = await idio({
  session: {
    keys: ['example-key'],
  },
  github: {
    client_id,
    client_secret,
    paths: {
      '/github': null, // no scope
      '/github-email': 'user:email',
    },
    redirectPath: '/github/redirect',
    async finish(ctx, token, scope, user) {
      // don't save whole user as cookie will be massive
      ctx.session.login = user.login
      ctx.session.token = token
      ctx.session.emails = user.emails
      await ctx.session.manuallyCommit()
      ctx.redirect('/')
    },
  },
}, { port: 5010 })
router.get('/', session, (ctx) => {
  const { login } = ctx.session
  ctx.type = 'html'
  if (login) ctx.body = `Hello, ${login}.
  <a href="/signout">Sign out</a>`
  else ctx.body = `<a href="/github">Sign in</a>`
})
router.get('/signout', session, (ctx) => {
  ctx.session = null
  ctx.redirect('/')
})
app.use(router.routes())
```

```js
[+] CLIENT_ID [+] CLIENT_SECRET 
{ 'set-cookie': 
   [ 'koa:sess=eyJnaXRoaWItc3RhdGUiOjMwMzQsIl9leHBpcmUiOjE1Nzk4Njk4NDMxMTQsIl9tYXhBZ2UiOjg2NDAwMDAwfQ==; path=/; expires=Fri, 24 Jan 2020 12:44:03 GMT; httponly',
     'koa:sess.sig=gEBIDbANy2rse2xTHamPS1Ig7dQ; path=/; expires=Fri, 24 Jan 2020 12:44:03 GMT; httponly' ],
  location: 'https://www.github.com/login/oauth/authorize?client_id=f0a8762e7329780e85de&redirect_uri=http%3A%2F%2Flocalhost%3A5010%2Fgithub%2Fredirect&state=3034&scope=user%3Aemail',
  'content-type': 'text/html; charset=utf-8',
  'content-length': '391',
  date: 'Thu, 23 Jan 2020 12:44:02 GMT',
  connection: 'close' }
```
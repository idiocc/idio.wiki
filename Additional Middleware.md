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


|  Name   |       Type       |                                                   Description                                                   |
| ------- | ---------------- | --------------------------------------------------------------------------------------------------------------- |
| session | <em>boolean</em> | `PRIVATE` do not set this property! You'll need to configure `session` above `github` in the middleware config. |

GitHub middleware allows to authorise users with GitHub OAuth protocol. You need to make sure that the session middleware is setup first (even without `use: true` property) so that the security code can be set in cookies to prevent man-in-the-middle attack.

The middleware will be installed on the app automatically, without having to set up routes for it.

A number of GitHub middleware can be installed, if an array is passed. This is useful for different scopes.

```js
const { CLIENT_ID: client_id, CLIENT_SECRET: client_secret } = process.env
async function finish(ctx, token, scope, user) {
  ctx.session.user = user
  ctx.session.token = token
  await ctx.session.manuallyCommit()
  ctx.redirect('/example')
}
const { url, app, middleware: { session }, router } = await idio({
  session: {
    keys: ['example-key'],
  },
  github: [{ // no scope auth
    client_id,
    client_secret,
    path: '/github',
    finish,
  }, { // email auth
    scope: 'user:email',
    client_id,
    client_secret,
    path: '/github-email',
    redirectPath: `/github/redirect`, // reuse prev one
    finish,
  }],
})
router.get('/example', session, (ctx) => {
  const { user = {} } = ctx.session
  ctx.body = JSON.stringify(user, null, 2)
})
router.get('/signout', session, (ctx) => {
  ctx.session = null
  ctx.redirect('/example')
})
app.use(router.routes())
```

```js
[+] CLIENT_ID [+] CLIENT_SECRET 
{ 'set-cookie': 
   [ 'koa:sess=eyJnaXRoaWItc3RhdGUiOjY0MywiX2V4cGlyZSI6MTU3OTc5NTcwMzk1OSwiX21heEFnZSI6ODY0MDAwMDB9; path=/; expires=Thu, 23 Jan 2020 16:08:23 GMT; httponly',
     'koa:sess.sig=YZJ4bBNG9EbivmegPPfLA9AATKQ; path=/; expires=Thu, 23 Jan 2020 16:08:23 GMT; httponly' ],
  location: 'https://www.github.com/login/oauth/authorize?client_id=f0a8762e7329780e85de&redirect_uri=http%3A%2F%2Flocalhost%3A5000%2Fgithub%2Fredirect&state=643&scope=user%3Aemail',
  'content-type': 'text/html; charset=utf-8',
  'content-length': '389',
  date: 'Wed, 22 Jan 2020 16:08:23 GMT',
  connection: 'close' }
```
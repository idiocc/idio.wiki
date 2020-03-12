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

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/0.svg]]
</a></p>

__<a name="type-jsonerrorsoptions">`JSONErrorsOptions`</a>__: Options for serving errors via JSON.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
  <th>Default</th>
 </tr></thead>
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
  <td rowSpan="3" align="center">exposeStack</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Whether to add the <code>stack</code> property to the returned object. Don't set to true unless on development environment.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">logClientErrors</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>true</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Whether to print client errors.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">clearIdio</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>true</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Removes <code>@idio/idio</code> lines from the error stack.
  </td>
 </tr>
</table>

This middleware will catch errors that happen during processing of requests, and serve it as a JSON object, with `error` and `stack` properties (when stack is explicitly exposed via the options). Passing `true` is equivalent to `{ use: true }` minimal options set.

There are 2 ways to throw client errors: either with `ctx.throw(4xx, 'client error')`, or by simply adding a `!` before an error message. The response is always served with status code 200, but the error is contained in the response object.

```js
const { url, app, middleware: { jsonErrors: [
  jsonErrors, jsonErrorsWithStack,
] }, router } = await idio({
  jsonErrors: [
    {},
    { exposeStack: true },
  ],
}, { port: 5011 })

const api = new Router()
const dev = new Router()
;[api, dev].forEach((r) => {
  r.get('/client1', () => {
    throw new Error('!Client Error')
  })
    .get('/client2', (ctx) => {
      ctx.throw(400, 'Incorrect data')
    })
    .get('/server', (ctx) => {
      ctx.throw(500, 'Not enough permissions')
    })
})
router.use('/api', jsonErrors, api.routes())
router.use('/dev', jsonErrorsWithStack, dev.routes())
app.use(router.routes())
```

```js
// GET /api/client1
!Client Error
{ error: 'Client Error' }
// GET /api/client2
!Incorrect data
{ error: 'Incorrect data' }
// GET /api/server
{ error: 'internal server error' }
// GET /dev/client1
!Client Error
{
  error: 'Client Error',
  stack: 'Error: !Client Error\n' +
    '    at /Users/zavr/idiocc/idio/wiki/Additional Middleware/example/json-errors.js:27:15\n' +
    '    at d (/Users/zavr/idiocc/idio/compile/idio.js:45:32)\n' +
    '    at /Users/zavr/idiocc/idio/compile/idio.js:5661:18\n' +
    '    at d (/Users/zavr/idiocc/idio/compile/idio.js:45:32)\n' +
    '    at /Users/zavr/idiocc/idio/compile/idio.js:3473:13\n' +
    '    at d (/Users/zavr/idiocc/idio/compile/idio.js:45:32)\n' +
    '    at /Users/zavr/idiocc/idio/compile/idio.js:5661:18\n' +
    '    at d (/Users/zavr/idiocc/idio/compile/idio.js:45:32)\n' +
    '    at /Users/zavr/idiocc/idio/compile/idio.js:51:12\n' +
    '    at a (/Users/zavr/idiocc/idio/compile/idio.js:5665:19)'
}
```

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/1.svg]]
</a></p>

__<a name="type-jsonbodyoptions">`JSONBodyOptions`</a>__: Options for json body parsing.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
  <th>Default</th>
 </tr></thead>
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
</table>

When an incoming request has the `application/json` content type, it will be collected into a buffer, parsed with _JSON.parse_, and saved into `ctx.request.body` for downstream middleware. If an error was encountered during parsing, the server will return status 400. Passing `true` is equivalent to `{ use: true }` minimal options set.

```js
const { url, app, middleware: { jsonBody }, router } = await idio({
  jsonBody: { },
}, { port: 5012 })
router.post('/', jsonBody, (ctx) => {
  ctx.body = ctx.request.body
})
app.use(router.routes())
```

```js
// request: { hello: 'world' }
200 { hello: 'world' }
// request: { data
400 Could not parse JSON.
```

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/2.svg]]
</a></p>



__<a name="type-githuboptions">`GitHubOptions`</a> extends <a href="https://github.com/idiocc/github#type-githuboauthconfig" title="Options for the program.">`GithubOAuthConfig`</a>__: Options for GitHub OAuth.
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

GitHub middleware allows to authorise users with GitHub OAuth protocol. You need to make sure that the session middleware is setup first (even without `use: true` property) so that the security code can be set in cookies to prevent the man-in-the-middle attack vector.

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
{
  'set-cookie': [
    'koa:sess=eyJnaXRoaWItc3RhdGUiOjc5ODQsIl9leHBpcmUiOjE1ODQwODgzNDk0NTIsIl9tYXhBZ2UiOjg2NDAwMDAwfQ==; path=/; expires=Fri, 13 Mar 2020 08:32:29 GMT; httponly',
    'koa:sess.sig=2pBYxj4VLaUyRoky4FmWi5vy8so; path=/; expires=Fri, 13 Mar 2020 08:32:29 GMT; httponly'
  ],
  location: 'https://www.github.com/login/oauth/authorize?client_id=f0a8762e7329780e85de&redirect_uri=http%3A%2F%2Flocalhost%3A5010%2Fgithub%2Fredirect&state=7984&scope=user%3Aemail',
  'content-type': 'text/html; charset=utf-8',
  'content-length': '391',
  date: 'Thu, 12 Mar 2020 08:32:29 GMT',
  connection: 'close'
}
```

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/3.svg]]
</a></p>

<strong><a name="type-logarithmoptions">`LogarithmOptions`</a> extends <a href="#type-_logarithmconfig" title="Options for the program."><code>_logarithm.Config</code></a></strong>: Options for logarithm.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
  <th>Default</th>
 </tr></thead>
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
</table>

<strong><a name="type-_logarithmconfig">`_logarithm.Config`</a></strong>: Options for the program.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
  <th>Default</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>app*</strong></td>
  <td><em>string</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The name of the website application.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>url*</strong></td>
  <td><em>string</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   ElasticSearch endpoint URL, e.g., <code>http://192.168.0.1:9200</code>.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">timeout</td>
  <td><em>number</em></td>
  <td rowSpan="3"><code>5000</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Timeout for the connection after which an error is shown.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">pipeline</td>
  <td><em>string</em></td>
  <td rowSpan="3"><code>info</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The pipeline in ElasticSearch, for example to parse GeoIP info and User-Agent.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">index</td>
  <td><em>string</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The name of the index. Defaults to the app name if not specified.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">strategy</td>
  <td colSpan="2"><em>(index: string, date: !Date) => string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td colSpan="2">
   How to construct the index name. By default, monthly strategy is used: <code>${index}-${yyyy}.${mm}</code>.<br/>
   <kbd><strong>index*</strong></kbd> <em><code>string</code></em>: The general name of the index.<br/>
   <kbd><strong>date*</strong></kbd> <em><code>!Date</code></em>: The date of the request.
  </td>
 </tr>
</table>

Logarithm is a middleware to send hits information over to _ElasticSearch_ cluster. The data will include status, path and headers of the request. The default pipeline is assumed to be `info` (we set it up to include geo-ip and user-agent processors, see below), but can be disabled.

You might also want to install [`logarithm`](https://github.com/artdecocode/logarithm) binary to perform various operations on _ElasticSearch_, such as setting up a pipeline for the middleware, creating snapshots and executing queries.

```js
const { url, app, router } = await idio({
  logarithm: {
    use: true,
    app: 'example.app',
    url: ELASTIC_URL,
  },
}, { port: 5013 })

router.get('/', (ctx) => {
  ctx.body = 'hello world'
})
router.post('/error', (ctx) => {
  ctx.throw(400, 'Incorrect data.')
})
app.use(router.routes())
```

```js
// GET /
/* > ELASTIC SERVER */
// > POST /example.app-2020.3/_doc
{
  app: 'example.app',
  method: 'GET',
  ip: '127.0.0.1',
  path: '/',
  headers: {
    'user-agent': 'Mozilla/5.0 (Node.JS) @rqt/aqt/1.4.0',
    'accept-encoding': 'gzip, deflate',
    host: 'localhost:5013',
    connection: 'close'
  },
  status: 200,
  date: '2020-03-12T08:32:30.122Z'
}
// POST /error
/* > ELASTIC SERVER */
// > POST /example.app-2020.3/_doc
{
  app: 'example.app',
  method: 'POST',
  ip: '127.0.0.1',
  path: '/error',
  headers: {
    'user-agent': 'Mozilla/5.0 (Node.JS) @rqt/aqt/1.4.0',
    'content-type': 'application/json',
    'content-length': '17',
    'accept-encoding': 'gzip, deflate',
    host: 'localhost:5013',
    connection: 'close'
  },
  status: 400,
  date: '2020-03-12T08:32:30.172Z'
}
```






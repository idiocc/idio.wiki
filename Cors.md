<a href="https://github.com/idiocc/idio"><img src="https://raw.github.com/idiocc/core/master/images/cors.svg?sanitize=true" align="left" height="100"></a> When making dynamic requests using JavaScript, such as _Ajax_ or _fetch_, browsers will check if they are allowed by sending an OPTION request first, to receive `CORS` headers. This middleware allows to respond to such requests with allowed security settings.

---

## On This Page

<a name="table-of-contents"></a>

- [On This Page](#on-this-page)
- [Example](#example)
- [`CorsOptions`](#type-corsoptions)
- [`_goa.CorsConfig`](#type-_goacorsconfig)

## Example

The example shows how to handle CORS requests both on production and local environments.

```js
const { url, app, router, middleware: { cors } } = await idio({
  cors: {
    origin: process.env.NODE_ENV == 'production' ?
      ['https://www.host.com', 'http://localhost:5000']:
      null,
  },
}, { port: null })
const api = new $Router()
api.get('/user', (ctx) => {
  ctx.body = { id: 3 }
})
router.use('/api', cors, api.routes())
app.use(async (ctx, next) => {
  console.log('//', ctx.method, ctx.path, 'FROM', ctx.get('origin'))
  await next()
})
app.use(router.routes())
```

On a localhost, the middleware receives `null` as the origin property, so that requests from any host are allowed.

```js
// GET /api/user FROM http://insecure.com
{ body: { id: 3 },
  headers: 
   { vary: 'Origin',
     'access-control-allow-origin': 'http://insecure.com',
     'content-type': 'application/json; charset=utf-8',
     'content-length': '8',
     date: 'Sun, 22 Dec 2019 07:34:05 GMT',
     connection: 'close' },
  statusCode: 200,
  statusMessage: 'OK' }
// GET /api/user FROM http://localhost:5000
{ body: { id: 3 },
  headers: 
   { vary: 'Origin',
     'access-control-allow-origin': 'http://localhost:5000',
     'content-type': 'application/json; charset=utf-8',
     'content-length': '8',
     date: 'Sun, 22 Dec 2019 07:34:05 GMT',
     connection: 'close' },
  statusCode: 200,
  statusMessage: 'OK' }
```

When deploying to a production server, the `NODE_ENV` will be read and only applicable hosts are applied. The server still returns data, but because the `Access-Control-Allow-Origin` header is missing, the browser will not process the response. The header is missing because an array is set as possible origins, if it was set to a string, it will set such header to the value passed in options, and the browser will be responsible to see if origins match. There's no difference security-wise.

```js
// GET /api/user FROM http://insecure.com
{ body: { id: 3 },
  headers: 
   { vary: 'Origin',
     'content-type': 'application/json; charset=utf-8',
     'content-length': '8',
     date: 'Sun, 22 Dec 2019 07:36:46 GMT',
     connection: 'close' },
  statusCode: 200,
  statusMessage: 'OK' }
// GET /api/user FROM http://localhost:5000
{ body: { id: 3 },
  headers: 
   { vary: 'Origin',
     'access-control-allow-origin': 'http://localhost:5000',
     'content-type': 'application/json; charset=utf-8',
     'content-length': '8',
     date: 'Sun, 22 Dec 2019 07:36:46 GMT',
     connection: 'close' },
  statusCode: 200,
  statusMessage: 'OK' }
```

> ^ The `access-control-allow-origin` is missing for the requests from _http://insecure.com_ and the browser won't process the response.

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/0.svg]]
</a></p>

CORS options extend the original package's config by allowing to set multiple origins as an array.

__<a name="type-corsoptions">`CorsOptions`</a>__
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
  <th>Default</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center">origin</td>
  <td><em>(string | Array&lt;string&gt; | function(<a href="https://github.com/idiocc/goa/wiki/Context#type-context" title="The context object for each request.">!_goa.Context</a>): string)</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The origin or an array of origins to accept as valid.
   <li>In case of an array, the origin from the request headers will be searched in the array, and if found, it will be returned (since browsers only support a single <code>Access-Control-Allow-Origin</code> header).</li>
   <li>If a function is passed, it should return the string with the origin to set.</li>
   <li>If not passed, the request origin is returned, allowing any origin to access the resource (use with caution).</li>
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
  <td><em><a href="#type-_goacorsconfig" title="Options for the program.">!_goa.CorsConfig</a></em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The CORS configuration.
  </td>
 </tr>
</table>

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/1.svg]]
</a></p>

Session configuration is from the <a href="https://github.com/idiocc/cors#type-corsconfig" title="Options for the program.">`@goa/cors`</a> package.

<strong><a name="type-_goacorsconfig">`_goa.CorsConfig`</a></strong>: Options for the program.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
  <th>Default</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center">origin</td>
  <td><em>(string | function(<a href="https://github.com/idiocc/goa/wiki/Context#type-context" title="The context object for each request.">!_goa.Context</a>))</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   <code>Access-Control-Allow-Origin</code> header, default is taken from the <code>Origin</code> request header.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">allowMethods</td>
  <td><em>(string | !Array&lt;string&gt;)</em></td>
  <td rowSpan="3"><code>GET,HEAD,PUT,POST,DELETE,PATCH</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   <code>Access-Control-Allow-Methods</code> header.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">exposeHeaders</td>
  <td><em>(string | !Array&lt;string&gt;)</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   <code>Access-Control-Expose-Headers</code> header.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">allowHeaders</td>
  <td><em>(string | !Array&lt;string&gt;)</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   <code>Access-Control-Allow-Headers</code> header.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">maxAge</td>
  <td><em>(string | number)</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   <code>Access-Control-Max-Age</code> header in seconds.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">credentials</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   <code>Access-Control-Max-Age</code> header in seconds.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">keepHeadersOnError</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>true</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Add set headers to <code>err.header</code> if an error is thrown.
  </td>
 </tr>
</table>

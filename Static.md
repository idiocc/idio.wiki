The static middleware can serve static files.

<img src="https://raw.github.com/idiocc/core/master/images/static.svg?sanitize=true" align="left" height="100">

<a name="table-of-contents"></a>

* [`StaticOptions`](#type-staticoptions)
* [`KoaStaticConfig`](#type-koastaticconfig)
- [`SetHeaders(res: !http.ServerResponse, path: string, stats: !fs.Stats): void`](#setheadersres-httpserverresponsepath-stringstats-fsstats-void)
- [Example](#example)

__<a name="type-staticoptions">`StaticOptions`</a>__: The top-level options when setting up the static middleware.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
  <th>Default</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>root*</strong></td>
  <td><em>(string | !Array&lt;string&gt;)</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Root or multiple roots from which to serve files.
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
  <td rowSpan="3" align="center">mount</td>
  <td><em>string</em></td>
  <td rowSpan="3"><code>/</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Path from which to serve files.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">maxage</td>
  <td><em>number</em></td>
  <td rowSpan="3"><code>0</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   How long to cache files for.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">config</td>
  <td><em><a href="https://github.com/koajs/session/#example" title="The configuration that is passed to koa-session.">KoaStaticConfig</a></em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   <code>koa-static</code> configuration.
  </td>
 </tr>
</table>

[](https://github.com/koajs/session/#example) __<a name="type-koastaticconfig">`KoaStaticConfig`</a>__: The configuration that is passed to koa-session.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
  <th>Default</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center">maxage</td>
  <td><em>number</em></td>
  <td rowSpan="3"><code>0</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Browser cache max-age in milliseconds.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">hidden</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Allow transfer of hidden files.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">index</td>
  <td><em>(string | boolean)</em></td>
  <td rowSpan="3"><code>index.html</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Default file name. Pass <code>false</code> to not have default name.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">defer</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   If <code>true</code>, serves after return next(), allowing any downstream middleware to respond first.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">gzip</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>true</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Try to serve the gzipped version of a file automatically when gzip is supported by a client and if the requested file with <code>.gz</code> extension exists.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">br</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>true</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Try to serve the brotli version of a file automatically when brotli is supported by a client and if the requested file with <code>.br</code> extension exists (note, that brotli is only accepted over https).
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">setHeaders</td>
  <td><em><a href="#setheadersres-httpserverresponsepath-stringstats-fsstats-void" title="The function which allows to set the headers prior to sending the response.">SetHeaders</a></em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Function to set custom headers on response.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">extensions</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Try to match extensions from passed array to search for file when no extension is sufficed in URL. First found is served.
  </td>
 </tr>
</table>

## <code><ins>SetHeaders</ins>(</code><sub><br/>&nbsp;&nbsp;`res: !http.ServerResponse,`<br/>&nbsp;&nbsp;`path: string,`<br/>&nbsp;&nbsp;`stats: !fs.Stats,`<br/></sub><code>): <i>void</i></code>
The function which allows to set the headers prior to sending the response.

 - <kbd><strong>res*</strong></kbd> <em><code><a href="https://nodejs.org/api/http.html#http_class_http_serverresponse" title="A writable stream that communicates data to the client. The second argument of the http.Server.on(&quot;request&quot;) event."><img src=".documentary/type-icons/node.png" alt="Node.JS Docs">!http.ServerResponse</a></code></em>: The server response object.
 - <kbd><strong>path*</strong></kbd> <em>`string`</em>: The path.
 - <kbd><strong>stats*</strong></kbd> <em><code>[!fs.Stats](https://nodejs.org/api/fs.html#fs_class_fs_stats)</code></em>: The stats object.

## Example

The `static` options slot accepts either a single, or multiple configuration items, which additionally can be mounted at certain path. The behaviour of serving files is to find the requested file in the root directory, and return its stream. With mount, the path will be prepended with the mount (must start with `/`), e.g., `example/t.dat` _->_`mount/t.dat` when `root` is `example` and `mount` is `mount`.

<table>
<tr><th><a href="example/index.js">Source</a></th><th>Output</th>
</tr><tr>
<td>

```js
const { url, app } = await idio({
  static: [{
    root: 'example', use: true,
  }, {
    root: 'd', use: true,
    mount: '/mount',
  }, {
    root: ['src', 'test'], use: true,
    mount: '/_',
  }],
})
```
</td>
<td>

```html
<!-- http://localhost:53713/app.css -->
body {
  font-size: larger;
} 

<!-- http://localhost:53713/mount/em.svg -->
<xml></xml> 

<!-- http://localhost:53713/_/fixture/test.txt -->
a test file
```
</td></tr>
<tr>
<td colspan="2">

<details>
<summary>Show Response Headers</summary>

```http
Content-Length: 29
Last-Modified: Thu, 18 Jul 2019 14:34:31 GMT
Cache-Control: max-age=0
Content-Type: text/css; charset=utf-8
Date: Fri, 20 Dec 2019 07:05:43 GMT
Connection: close

Content-Length: 11
Last-Modified: Thu, 18 Jul 2019 14:47:20 GMT
Cache-Control: max-age=0
Content-Type: image/svg+xml
Date: Fri, 20 Dec 2019 07:05:43 GMT
Connection: close

Content-Length: 12
Last-Modified: Sun, 12 May 2019 15:06:56 GMT
Cache-Control: max-age=0
Content-Type: text/plain; charset=utf-8
Date: Fri, 20 Dec 2019 07:05:43 GMT
Connection: close
```
</details>
</td>
</tr>
</table>

<a href="https://github.com/idiocc/idio"><img src="https://raw.github.com/idiocc/core/master/images/compress.svg?sanitize=true" align="left" height="100"></a> Compression allows to gzip server response and minimise the number of bytes transmitted. The browser will use decompression algorithm to restore the original data. This might increase the CPU usage on devices however using compression is an industry standard today.


---

## On This Page

<a name="table-of-contents"></a>

- [On This Page](#on-this-page)
- [Example](#example)
- [`CompressOptions`](#type-compressoptions)
- [`_goa.CompressConfig`](#type-_goacompressconfig)

## Example

Below we show to to setup the compression middleware.

```js
const { url, app, router } = await idio({
  compress: {
    use: true,
  },
}, { port: null })
router.use(async (ctx, next) => {
  console.log('//', ctx.method, ctx.path)
  await next()
})
app.use(router.routes())

router.get('/file/:filename', (ctx) => {
  const { filename } = ctx.params
  ctx.type = parse(filename).ext
  ctx.body = createReadStream(join(
    'example/wiki', filename))
})
router.get('/raw/:filename', (ctx) => {
  const { filename } = ctx.params
  // disable compression manually
  ctx.compress = false
  ctx.body = readFileSync(join(
    'example/wiki', filename))
})
```

```js
// GET /file/session.js
{
  vary: 'Accept-Encoding',
  'content-type': 'application/javascript; charset=utf-8',
  'content-encoding': 'gzip',
  date: 'Thu, 12 Mar 2020 08:32:25 GMT',
  connection: 'close',
  'transfer-encoding': 'chunked'
}

// GET /raw/session.js
{
  vary: 'Accept-Encoding',
  'content-type': 'application/octet-stream',
  'content-length': '1956',
  date: 'Thu, 12 Mar 2020 08:32:25 GMT',
  connection: 'close'
}
```

When requesting files larger than default threshold (`1024` bytes), the server will respond with `gzip` content-encoding header, if the client accepts it. After setting `ctx.compress` to `false` manually, the compression will be skipped for that particular route.

When setting the `ctx.body` to an instance of _Stream_ or _Buffer_, it is important to specify `ctx.type` also, so that the filter can deduct whether the type is compressible.

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/0.svg]]
</a></p>

Compression options extend the compression configuration from the <a href="https://github.com/idiocc/compress#type-compressconfig">`@goa/compress`</a> package, and override the default `flush` property to set to `Z_SYNC_FLUSH`.

<strong><a name="type-compressoptions">`CompressOptions`</a> extends [<code>_goa.CompressConfig</code>](#type-_goacompressconfig)</strong>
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
  <td rowSpan="3" align="center">flush</td>
  <td><em>number</em></td>
  <td rowSpan="3"><code>Z_SYNC_FLUSH</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>

Deflate flush method for [zlib options](https://nodejs.org/api/zlib.html#zlib_class_options).
Must be one of the constants, e.g.,
```js
import { constants } from 'zlib'
idio({ compress: { flush: constants.Z_FULL_FLUSH } })
```
  </td>
 </tr>
</table>

<strong><a name="type-_goacompressconfig">`_goa.CompressConfig`</a> extends <a href="https://nodejs.org/api/zlib.html#zlib_class_options" title="Each zlib-based class takes an options object. All options are optional.">`zlib.ZlibOptions`</a></strong>
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
  <th>Default</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center">threshold</td>
  <td><em>number</em></td>
  <td rowSpan="3"><code>1024</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Minimum response size in bytes to compress.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">filter</td>
  <td colSpan="2"><em>(type?: string) => boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td colSpan="2">
   An optional function that checks the response content type to decide whether to compress. By default, it uses <code>compressible</code>.<br/>
   <kbd>type</kbd> <em><code>string</code></em> (optional): The content type of the response.
  </td>
 </tr>
</table>

Passing `true` is equivalent to `{ use: true }` minimal options set.
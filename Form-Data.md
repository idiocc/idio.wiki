<img src="https://raw.github.com/idiocc/core/master/images/multer.svg?sanitize=true" align="left" height="100">

File uploads on the internet are usually performed by attaching files to a form, and the browser encodes the request into `@multipart/form-data` format, that includes a boundary and the filename. The Form Data middleware allows to decompose the incoming request and extract binary data from it. Even if there are no files, the forms can also be handled using this functionality.


<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/0.svg]]
</a></p>

The options extend the configuration as shortcuts for _FormData_ instance methods, such as `.any .array .none .fields .single`. If none of them are set, the created instance of _FormData_ will be accessed via the `middleware` return property. When any of the shortcuts options were specified, the middleware function will be returned instead.

<strong><a name="type-formdataoptions">`FormDataOptions`</a> extends <a href="#type-_multipartformdataconfig" title="The configuration for the instance."><code>_multipart.FormDataConfig</code></a></strong>: Options for Form Data (and file uploads) streams handling.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center">any</td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Create middleware function for any type of upload.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">array</td>
  <td><em>{ name: string, maxFiles: number }</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Accept multiple files given the field name and the maximum number of uploaded files.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">fields</td>
  <td><em>!Array&lt;<a href="https://github.com/idiocc/multer#type-formdatafield" title="The item to use in the `.fields` method.">_multipart.FormDataField</a>&gt;</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Accept uploads according to the configuration.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">none</td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Don't accept any file uploads.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">single</td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Accept a single file at the given fieldname.
  </td>
 </tr>
</table>

Without options, middleware functions can be generated using `.any`, `.single`, _etc_ methods on the instance.

<strong><a name="type-_multipartformdata">`_multipart.FormData`</a></strong>: An instance to create middleware.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><ins>constructor</ins></td>
  <td><em>new (options?: <a href="#type-_multipartformdataconfig" title="The configuration for the instance.">!_multipart.FormDataConfig</a>) => <a href="#type-_multipartformdata" title="An instance to create middleware.">_multipart.FormData</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Creates a new form-data instance.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>single</ins></td>
  <td><em>(name: string) => <a href="https://github.com/idiocc/goa/wiki/Application#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!_goa.Middleware</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Accept a single file.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>array</ins></td>
  <td><em>(name: string, maxFiles: number) => <a href="https://github.com/idiocc/goa/wiki/Application#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!_goa.Middleware</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Accept multiple files.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>fields</ins></td>
  <td><em>(fields: !Array&lt;<a href="https://github.com/idiocc/multer#type-formdatafield" title="The item to use in the `.fields` method.">_multipart.FormDataField</a>&gt;) => <a href="https://github.com/idiocc/goa/wiki/Application#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!_goa.Middleware</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Accept files according to the configured fields.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>none</ins></td>
  <td><em>() => <a href="https://github.com/idiocc/goa/wiki/Application#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!_goa.Middleware</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Do not accept files, only fields.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>any</ins></td>
  <td><em>() => <a href="https://github.com/idiocc/goa/wiki/Application#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!_goa.Middleware</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Accept any fields and files.
  </td>
 </tr>
</table>

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/1.svg]]
</a></p>

The configuration is from the <a href="https://github.com/idiocc/multer#type-formdataconfig" title="The configuration for the instance.">`@multipart/form-data`</a> package.

<strong><a name="type-_multipartformdataconfig">`_multipart.FormDataConfig`</a></strong>: The configuration for the instance.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
  <th>Default</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center">dest</td>
  <td><em>string</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The directory where to store the files using the <code>DiskStorage</code>. If not specified, files will be saved in the system's temp directory (<code>os.tmpdir()</code>).
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">storage</td>
  <td><em>_multipart.FormDataStorageEngine</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   An <em>instance</em> of a custom storage engine.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">fileFilter</td>
  <td><em>_multipart.FormDataFileFilter</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The file filter.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">limits</td>
  <td><em><a href="https://github.com/idiocc/busboy#type-busboylimits" title="Various limits on incoming data.">_goa.BusBoyLimits</a></em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The limits of the uploaded data.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">preservePath</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Whether to keep the full path of files instead of just the base name.
  </td>
 </tr>
</table>

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/2.svg]]
</a></p>

If files, or file, were extracted from the request, they will be assigned to `ctx` on `.file` or `.files` property by _Idio_ (the middleware will also assign `ctx.request.file[s]`). The type of this variable depends on the way the middleware was setup (`.fields`/`.array`/`.file` _etc_).

<strong><a name="type-_multipartformdatafile">`_multipart.FormDataFile`</a></strong>: The information about each file.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>fieldname*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The field name specified in the form.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>originalname*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The name of the file on the user's computer.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>encoding*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The encoding type of the file.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>mimetype*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The mime type of the file.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>size*</strong></td>
  <td><em>number</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The size of the file in bytes.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>destination*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The folder to which the file has been saved. Set by <em>DiskStorage</em>.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>filename*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The name of the file within the <code>destination</code>. Set by <em>DiskStorage</em>.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>path*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The full path to the uploaded file. Set by <em>DiskStorage</em>.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>buffer*</strong></td>
  <td><em>Buffer</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The <code>Buffer</code> of the entire file. Set by <em>MemoryStorage</em>.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>stream*</strong></td>
  <td><em><a href="https://nodejs.org/api/stream.html#stream_readable_streams" title="A stream that pushes data when it becomes available."><img src=".documentary/type-icons/node-even.png" alt="Node.JS Docs">stream.Readable</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The <em>Readable</em> stream with the file data. This stream should not be read other than by a storage engine.
  </td>
 </tr>
</table>

The request object on the context will also be assigned the `.body` property with parsed key-value pairs.

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/3.svg]]
</a></p>

## Storage

To enable storage on the hard drive, pass the `dest` property, otherwise files will be saved in memory, and their contents accessed via **buffer** property: `ctx.file.buffer`.
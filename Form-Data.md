<img src="https://raw.github.com/idiocc/core/master/images/multer.svg?sanitize=true" align="left" height="100">

File uploads on the internet are usually performed by attaching files to a form, and the browser encodes the request into `@multipart/form-data` format, that includes a boundary and the filename. The Form Data middleware allows to decompose the incoming request and extract binary data from it. Even if there are no files, the forms can also be handled using this functionality.


<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/0.svg]]
</a></p>

_Form Data_ options currently don't support any options. The instance of _FormData_ must be accessed via the `middleware` return property.

__<a name="type-formdataoptions">`FormDataOptions`</a>__
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center">config</td>
  <td><em><a href="https://github.com/idiocc/multer#type-formdataconfig" title="The configuration for the instance.">_multipart.FormDataConfig</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The configuration object configuration.
  </td>
 </tr>
</table>

The actual middleware functions can be generated using `.any`, `.single`, _etc_ methods on the instance.

<strong><a name="type-_multipartformdata">`_multipart.FormData`</a></strong>: An instance to create middleware.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><ins>constructor</ins></td>
  <td><em>new (options?: <a href="https://github.com/idiocc/multer#type-formdataconfig" title="The configuration for the instance.">!_multipart.FormDataConfig</a>) => <a href="#type-_multipartformdata" title="An instance to create middleware.">_multipart.FormData</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Creates a new form-data instance.<br/>
   <kbd>options</kbd> <em><code><a href="https://github.com/idiocc/multer#type-formdataconfig" title="The configuration for the instance.">!_multipart.FormDataConfig</a></code></em> (optional): The options for the instance.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>single</ins></td>
  <td><em>(name: string) => <a href="https://github.com/idiocc/goa/wiki/Application#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!_goa.Middleware</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Accept a single file.<br/>
   <kbd><strong>name*</strong></kbd> <em><code>string</code></em>: The name of the field.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>array</ins></td>
  <td><em>(name: string, maxFiles: string) => <a href="https://github.com/idiocc/goa/wiki/Application#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!_goa.Middleware</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Accept multiple files.<br/>
   <kbd><strong>name*</strong></kbd> <em><code>string</code></em>: The name of the field.<br/>
   <kbd><strong>maxFiles*</strong></kbd> <em><code>string</code></em>: The maximum number of files.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>fields</ins></td>
  <td><em>(fields: !Array&lt;<a href="https://github.com/idiocc/multer#type-formdatafield" title="The item to use in the `.fields` method.">_multipart.FormDataField</a>&gt;) => <a href="https://github.com/idiocc/goa/wiki/Application#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!_goa.Middleware</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Accept files according to the configured fields.<br/>
   <kbd><strong>fields*</strong></kbd> <em><code>!Array&lt;<a href="https://github.com/idiocc/multer#type-formdatafield" title="The item to use in the `.fields` method.">_multipart.FormDataField</a>&gt;</code></em>: The fields to accept.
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

The configuration is from the <a href="https://github.com/idiocc/multer#type-formdata" title="An instance to create middleware.">`@multipart/form-data`</a> package.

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

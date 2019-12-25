The router is the same as the original router, but it's been assigned all methods for developer experience.

<strong><a name="type-router">`Router`</a> extends <a href="https://github.com/idiocc/goa-router/wiki/Home#type-router" title="Router For Goa Apps."><code>_goa.Router</code></a></strong>: The router decorated with HTTP method properties.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><ins>constructor</ins></td>
  <td><em>new () => <a href="#type-router" title="The router decorated with HTTP method properties.">Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Constructor method.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>acl</ins></td>
  <td><em>(...nameOrPathOrMiddleware: (string | !RegExp | <a href="Home#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>)[]) => <a href="#type-router" title="The router decorated with HTTP method properties.">!Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Handle <code>ACL</code> requests. The signature accepts 3 possible ways of assigning a route:
```js
router.acl(name, path, ...middleware)
router.acl(path, ...middleware)
router.acl(...middleware)
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>bind</ins></td>
  <td><em>(...nameOrPathOrMiddleware: (string | !RegExp | <a href="Home#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>)[]) => <a href="#type-router" title="The router decorated with HTTP method properties.">!Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Handle <code>BIND</code> requests. The signature accepts 3 possible ways of assigning a route:
```js
router.bind(name, path, ...middleware)
router.bind(path, ...middleware)
router.bind(...middleware)
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>checkout</ins></td>
  <td><em>(...nameOrPathOrMiddleware: (string | !RegExp | <a href="Home#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>)[]) => <a href="#type-router" title="The router decorated with HTTP method properties.">!Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Handle <code>CHECKOUT</code> requests. The signature accepts 3 possible ways of assigning a route:
```js
router.checkout(name, path, ...middleware)
router.checkout(path, ...middleware)
router.checkout(...middleware)
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>connect</ins></td>
  <td><em>(...nameOrPathOrMiddleware: (string | !RegExp | <a href="Home#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>)[]) => <a href="#type-router" title="The router decorated with HTTP method properties.">!Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Handle <code>CONNECT</code> requests. The signature accepts 3 possible ways of assigning a route:
```js
router.connect(name, path, ...middleware)
router.connect(path, ...middleware)
router.connect(...middleware)
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>copy</ins></td>
  <td><em>(...nameOrPathOrMiddleware: (string | !RegExp | <a href="Home#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>)[]) => <a href="#type-router" title="The router decorated with HTTP method properties.">!Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Handle <code>COPY</code> requests. The signature accepts 3 possible ways of assigning a route:
```js
router.copy(name, path, ...middleware)
router.copy(path, ...middleware)
router.copy(...middleware)
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>delete</ins></td>
  <td><em>(...nameOrPathOrMiddleware: (string | !RegExp | <a href="Home#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>)[]) => <a href="#type-router" title="The router decorated with HTTP method properties.">!Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Handle <code>DELETE</code> requests. The signature accepts 3 possible ways of assigning a route:
```js
router.delete(name, path, ...middleware)
router.delete(path, ...middleware)
router.delete(...middleware)
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>get</ins></td>
  <td><em>(...nameOrPathOrMiddleware: (string | !RegExp | <a href="Home#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>)[]) => <a href="#type-router" title="The router decorated with HTTP method properties.">!Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Handle <code>GET</code> requests. The signature accepts 3 possible ways of assigning a route:
```js
router.get(name, path, ...middleware)
router.get(path, ...middleware)
router.get(...middleware)
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>head</ins></td>
  <td><em>(...nameOrPathOrMiddleware: (string | !RegExp | <a href="Home#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>)[]) => <a href="#type-router" title="The router decorated with HTTP method properties.">!Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Handle <code>HEAD</code> requests. The signature accepts 3 possible ways of assigning a route:
```js
router.head(name, path, ...middleware)
router.head(path, ...middleware)
router.head(...middleware)
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>link</ins></td>
  <td><em>(...nameOrPathOrMiddleware: (string | !RegExp | <a href="Home#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>)[]) => <a href="#type-router" title="The router decorated with HTTP method properties.">!Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Handle <code>LINK</code> requests. The signature accepts 3 possible ways of assigning a route:
```js
router.link(name, path, ...middleware)
router.link(path, ...middleware)
router.link(...middleware)
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>lock</ins></td>
  <td><em>(...nameOrPathOrMiddleware: (string | !RegExp | <a href="Home#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>)[]) => <a href="#type-router" title="The router decorated with HTTP method properties.">!Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Handle <code>LOCK</code> requests. The signature accepts 3 possible ways of assigning a route:
```js
router.lock(name, path, ...middleware)
router.lock(path, ...middleware)
router.lock(...middleware)
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>merge</ins></td>
  <td><em>(...nameOrPathOrMiddleware: (string | !RegExp | <a href="Home#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>)[]) => <a href="#type-router" title="The router decorated with HTTP method properties.">!Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Handle <code>MERGE</code> requests. The signature accepts 3 possible ways of assigning a route:
```js
router.merge(name, path, ...middleware)
router.merge(path, ...middleware)
router.merge(...middleware)
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>mkactivity</ins></td>
  <td><em>(...nameOrPathOrMiddleware: (string | !RegExp | <a href="Home#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>)[]) => <a href="#type-router" title="The router decorated with HTTP method properties.">!Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Handle <code>MKACTIVITY</code> requests. The signature accepts 3 possible ways of assigning a route:
```js
router.mkactivity(name, path, ...middleware)
router.mkactivity(path, ...middleware)
router.mkactivity(...middleware)
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>mkcalendar</ins></td>
  <td><em>(...nameOrPathOrMiddleware: (string | !RegExp | <a href="Home#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>)[]) => <a href="#type-router" title="The router decorated with HTTP method properties.">!Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Handle <code>MKCALENDAR</code> requests. The signature accepts 3 possible ways of assigning a route:
```js
router.mkcalendar(name, path, ...middleware)
router.mkcalendar(path, ...middleware)
router.mkcalendar(...middleware)
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>mkcol</ins></td>
  <td><em>(...nameOrPathOrMiddleware: (string | !RegExp | <a href="Home#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>)[]) => <a href="#type-router" title="The router decorated with HTTP method properties.">!Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Handle <code>MKCOL</code> requests. The signature accepts 3 possible ways of assigning a route:
```js
router.mkcol(name, path, ...middleware)
router.mkcol(path, ...middleware)
router.mkcol(...middleware)
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>move</ins></td>
  <td><em>(...nameOrPathOrMiddleware: (string | !RegExp | <a href="Home#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>)[]) => <a href="#type-router" title="The router decorated with HTTP method properties.">!Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Handle <code>MOVE</code> requests. The signature accepts 3 possible ways of assigning a route:
```js
router.move(name, path, ...middleware)
router.move(path, ...middleware)
router.move(...middleware)
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>notify</ins></td>
  <td><em>(...nameOrPathOrMiddleware: (string | !RegExp | <a href="Home#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>)[]) => <a href="#type-router" title="The router decorated with HTTP method properties.">!Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Handle <code>NOTIFY</code> requests. The signature accepts 3 possible ways of assigning a route:
```js
router.notify(name, path, ...middleware)
router.notify(path, ...middleware)
router.notify(...middleware)
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>options</ins></td>
  <td><em>(...nameOrPathOrMiddleware: (string | !RegExp | <a href="Home#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>)[]) => <a href="#type-router" title="The router decorated with HTTP method properties.">!Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Handle <code>OPTIONS</code> requests. The signature accepts 3 possible ways of assigning a route:
```js
router.options(name, path, ...middleware)
router.options(path, ...middleware)
router.options(...middleware)
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>patch</ins></td>
  <td><em>(...nameOrPathOrMiddleware: (string | !RegExp | <a href="Home#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>)[]) => <a href="#type-router" title="The router decorated with HTTP method properties.">!Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Handle <code>PATCH</code> requests. The signature accepts 3 possible ways of assigning a route:
```js
router.patch(name, path, ...middleware)
router.patch(path, ...middleware)
router.patch(...middleware)
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>post</ins></td>
  <td><em>(...nameOrPathOrMiddleware: (string | !RegExp | <a href="Home#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>)[]) => <a href="#type-router" title="The router decorated with HTTP method properties.">!Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Handle <code>POST</code> requests. The signature accepts 3 possible ways of assigning a route:
```js
router.post(name, path, ...middleware)
router.post(path, ...middleware)
router.post(...middleware)
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>propfind</ins></td>
  <td><em>(...nameOrPathOrMiddleware: (string | !RegExp | <a href="Home#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>)[]) => <a href="#type-router" title="The router decorated with HTTP method properties.">!Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Handle <code>PROPFIND</code> requests. The signature accepts 3 possible ways of assigning a route:
```js
router.propfind(name, path, ...middleware)
router.propfind(path, ...middleware)
router.propfind(...middleware)
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>proppatch</ins></td>
  <td><em>(...nameOrPathOrMiddleware: (string | !RegExp | <a href="Home#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>)[]) => <a href="#type-router" title="The router decorated with HTTP method properties.">!Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Handle <code>PROPPATCH</code> requests. The signature accepts 3 possible ways of assigning a route:
```js
router.proppatch(name, path, ...middleware)
router.proppatch(path, ...middleware)
router.proppatch(...middleware)
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>purge</ins></td>
  <td><em>(...nameOrPathOrMiddleware: (string | !RegExp | <a href="Home#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>)[]) => <a href="#type-router" title="The router decorated with HTTP method properties.">!Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Handle <code>PURGE</code> requests. The signature accepts 3 possible ways of assigning a route:
```js
router.purge(name, path, ...middleware)
router.purge(path, ...middleware)
router.purge(...middleware)
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>put</ins></td>
  <td><em>(...nameOrPathOrMiddleware: (string | !RegExp | <a href="Home#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>)[]) => <a href="#type-router" title="The router decorated with HTTP method properties.">!Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Handle <code>PUT</code> requests. The signature accepts 3 possible ways of assigning a route:
```js
router.put(name, path, ...middleware)
router.put(path, ...middleware)
router.put(...middleware)
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>rebind</ins></td>
  <td><em>(...nameOrPathOrMiddleware: (string | !RegExp | <a href="Home#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>)[]) => <a href="#type-router" title="The router decorated with HTTP method properties.">!Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Handle <code>REBIND</code> requests. The signature accepts 3 possible ways of assigning a route:
```js
router.rebind(name, path, ...middleware)
router.rebind(path, ...middleware)
router.rebind(...middleware)
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>report</ins></td>
  <td><em>(...nameOrPathOrMiddleware: (string | !RegExp | <a href="Home#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>)[]) => <a href="#type-router" title="The router decorated with HTTP method properties.">!Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Handle <code>REPORT</code> requests. The signature accepts 3 possible ways of assigning a route:
```js
router.report(name, path, ...middleware)
router.report(path, ...middleware)
router.report(...middleware)
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>search</ins></td>
  <td><em>(...nameOrPathOrMiddleware: (string | !RegExp | <a href="Home#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>)[]) => <a href="#type-router" title="The router decorated with HTTP method properties.">!Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Handle <code>SEARCH</code> requests. The signature accepts 3 possible ways of assigning a route:
```js
router.search(name, path, ...middleware)
router.search(path, ...middleware)
router.search(...middleware)
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>source</ins></td>
  <td><em>(...nameOrPathOrMiddleware: (string | !RegExp | <a href="Home#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>)[]) => <a href="#type-router" title="The router decorated with HTTP method properties.">!Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Handle <code>SOURCE</code> requests. The signature accepts 3 possible ways of assigning a route:
```js
router.source(name, path, ...middleware)
router.source(path, ...middleware)
router.source(...middleware)
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>subscribe</ins></td>
  <td><em>(...nameOrPathOrMiddleware: (string | !RegExp | <a href="Home#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>)[]) => <a href="#type-router" title="The router decorated with HTTP method properties.">!Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Handle <code>SUBSCRIBE</code> requests. The signature accepts 3 possible ways of assigning a route:
```js
router.subscribe(name, path, ...middleware)
router.subscribe(path, ...middleware)
router.subscribe(...middleware)
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>trace</ins></td>
  <td><em>(...nameOrPathOrMiddleware: (string | !RegExp | <a href="Home#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>)[]) => <a href="#type-router" title="The router decorated with HTTP method properties.">!Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Handle <code>TRACE</code> requests. The signature accepts 3 possible ways of assigning a route:
```js
router.trace(name, path, ...middleware)
router.trace(path, ...middleware)
router.trace(...middleware)
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>unbind</ins></td>
  <td><em>(...nameOrPathOrMiddleware: (string | !RegExp | <a href="Home#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>)[]) => <a href="#type-router" title="The router decorated with HTTP method properties.">!Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Handle <code>UNBIND</code> requests. The signature accepts 3 possible ways of assigning a route:
```js
router.unbind(name, path, ...middleware)
router.unbind(path, ...middleware)
router.unbind(...middleware)
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>unlink</ins></td>
  <td><em>(...nameOrPathOrMiddleware: (string | !RegExp | <a href="Home#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>)[]) => <a href="#type-router" title="The router decorated with HTTP method properties.">!Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Handle <code>UNLINK</code> requests. The signature accepts 3 possible ways of assigning a route:
```js
router.unlink(name, path, ...middleware)
router.unlink(path, ...middleware)
router.unlink(...middleware)
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>unlock</ins></td>
  <td><em>(...nameOrPathOrMiddleware: (string | !RegExp | <a href="Home#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>)[]) => <a href="#type-router" title="The router decorated with HTTP method properties.">!Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Handle <code>UNLOCK</code> requests. The signature accepts 3 possible ways of assigning a route:
```js
router.unlock(name, path, ...middleware)
router.unlock(path, ...middleware)
router.unlock(...middleware)
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>unsubscribe</ins></td>
  <td><em>(...nameOrPathOrMiddleware: (string | !RegExp | <a href="Home#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>)[]) => <a href="#type-router" title="The router decorated with HTTP method properties.">!Router</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Handle <code>UNSUBSCRIBE</code> requests. The signature accepts 3 possible ways of assigning a route:
```js
router.unsubscribe(name, path, ...middleware)
router.unsubscribe(path, ...middleware)
router.unsubscribe(...middleware)
```
  </td>
 </tr>
</table>
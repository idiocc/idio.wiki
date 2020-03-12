<img src="https://raw.github.com/idiocc/core/master/images/frontend.svg?sanitize=true" align="left" height="100">

Latest browsers support pretty much all JavaScript features that are used to write modern code. Therefore, if a front-end package publishes its source code, it's possible to just execute it in the browser, without compiling or transpiling it. The only problem is that browser won't be able to handle `import packageName from 'package-name'`, since modules must be imported by path. Therefore, the frontend middleware will patch the source code to update those cases.

This middleware also allows to serve JSX files by transpiling them on-the-fly using a sinple JSX parser (no proper ASTs). Although there are some [limitations](#todo--jsx-limitations), the parser works great


_Front End_ options just extend the _Front End_ <a href="https://github.com/idiocc/frontend#type-frontendconfig" title="Options for the middleware.">configuration record</a>, providing the `.use` method.

__<a name="type-frontendoptions">`FrontEndOptions`</a> extends <a href="#type-frontendconfig" title="Options for the middleware.">`FrontEndConfig`</a>__: Options for the frontend.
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
  <td rowSpan="3" align="center">hotReload</td>
  <td><em>(boolean | HotReloadOptions)</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Options to enable hot reload of exported functions and classes. Can simply pass <code>true</code> to activate.
  </td>
 </tr>
</table>

__<a name="type-frontendconfig">`FrontEndConfig`</a>__: Options for the middleware.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
  <th>Default</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center">directory</td>
  <td><em>(string | !Array&lt;string&gt;)</em></td>
  <td rowSpan="3"><code>frontend</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The directory or directories from which to serve files.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">mount</td>
  <td><em>string</em></td>
  <td rowSpan="3"><code>.</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The directory on which to mount. The dirname must be inside the mount. E.g., to serve <code>example/src/index.js</code> from <code>/src/index.js</code>, the <strong>mount</strong> is <code>example/src</code> and <strong>directory</strong> is <code>src</code>.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">override</td>
  <td><em>!Object&lt;string, string&gt;</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Instead of resolving the <em>package.json</em> path for packages and looking up the module and main fields, paths can be passed manually in the override. E.g., <code>{ preact: '/node_modules/preact/src/preact.js' }</code> will serve the source code of <em>Preact</em> instead of the resolved dist version.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">pragma</td>
  <td><em>string</em></td>
  <td rowSpan="3"><code>import { h } from 'preact'</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The pragma function to import. This enables to skip writing <code>h</code> at the beginning of each file. JSX will be transpiled to have <code>h</code> pragma, therefore to use React it's possible to do <code>import { createElement: h } from 'react'</code>.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">log</td>
  <td><em>(boolean | !Function)</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Log to console when source files were patched.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">jsxOptions</td>
  <td><em><a href="https://github.com/a-la/jsx#type-config" title="Options for the program.">!_alaJsx.Config</a></em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Options for the transpiler.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">exportClasses</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>true</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   When serving CSS, also export class names.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">hotReload</td>
  <td><em><a href="https://github.com/idiocc/frontend#type-hotreload" title="Options for hot reload (real-time automatic update of code in browser).">!HotReload</a></em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Enable hot reload for modules. Requires at least to implement <code>getServer</code> method so that WebSocket listener can be set up on the HTTP server.
  </td>
 </tr>
</table>

The middleware will assign the `etag` on the response which is equal to the date when the patched file changed. This means that the browser will cache the file without the middleware having to do the work again which is useful to speed up development by preserving memory.

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/0.svg]]
</a></p>

## Example

By default, the `frontend` directory is used to serve files, but it can be changes and multiple folders can be specified in the config. Files can be served without the extension, and when requesting a directory, the middleware will redirect to the index file. Scripts can also import CSS styles, and the middleware will serve them via dynamic JS.

```js
const { url, app } = await idio({
  async log(ctx, next) {
    console.log('//', ctx.method, ctx.path)
    await next()
  },
  frontend: {
    use: true,
    directory: [
      'wiki/Front-End/frontend',
      'example/frontend',
    ],
  },
})
```

```jsx
// GET /wiki/Front-End/frontend/Example
import { h } from '/node_modules/preact/dist/preact.mjs'
import { Component } from '/node_modules/preact/dist/preact.mjs'
import { $Example } from './style.css'

export default class Example extends Component {
  render() {
    return (h('div',{className:$Example},
      `Idio Web Server.`
    ))
  }
}

// GET /wiki/Front-End/frontend/index
import { h } from '/node_modules/preact/dist/preact.mjs'
import { render } from '/node_modules/preact/dist/preact.mjs'
import Example from './Example'

render(Example, document.body)
// GET /wiki/Front-End/frontend
/*
 * status: 302,
 * location: /wiki/Front-End/frontend/index.jsx 
 */

// GET /wiki/Front-End/frontend/style.css
(function Re(a = "") {
  let b;
  window["wiki-Front-End-frontend-style"] ? (b = window["wiki-Front-End-frontend-style"], b.innerText = "") : (b = document.createElement("style"), b.id = "wiki-Front-End-frontend-style", document.head.appendChild(b));
  b.type = "text/css";
  b.styleSheet ? b.styleSheet.cssText = a : b.appendChild(document.createTextNode(a));
})(`body {
  font-size: large;
}
.Example {
  color: ghostwhite;
}`)
export const $Example = 'Example'
```

Class names can be extracted from stylesheets also using `import` statements. Front End has very basic class detection name. This feature can be used together with _ÀLaMode_ when building package for publishing, and _Depack_ when creating deployable web bundles. The point of importing classes like that is that they can be renamed with _Closure Stylesheets_.

### Mounting

The paths used to serve front-end files will have to contain the path to the frontend dir passed during configuration. To mount them on a separate path, the `mount` config option can be used, however the served folder must be inside of the mount point as shown below.

```js
const { url, app } = await idio({
  async log(ctx, next) {
    console.log('//', ctx.method, ctx.path)
    await next()
  },
  // serves from example/wiki/frontend at /frontend
  frontend: {
    use: true,
    directory: 'frontend',
    mount: 'wiki/Front-End',
  },
}, { port: null })
```

```jsx
// GET /frontend/index
import { h } from '/../../node_modules/preact/dist/preact.mjs'
import { render } from '/../../node_modules/preact/dist/preact.mjs'
import Example from './Example'

render(Example, document.body)
```

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/1.svg]]
</a></p>

## Hot Reload

The middleware supports native module reload, via a simple hack: we'll add a very short code at the bottom of each served file that will update exported bindings from that file. If a function is updated, it will be replaced, whereas if a class is updated, it's prototype will receive new properties.

> It's recommended to install the `node-watch` dependency for this feature, as native Node watching is pretty buggy and some IDEs fire update events twice..

```js
const { url, app } = await idio({
  async log(ctx, next) {
    console.log('//', ctx.method, ctx.path)
    await next()
  },
  frontend: {
    use: true,
    directory: 'wiki/Front-End/frontend',
    hotReload: true, // enable reload
  },
})
```

```jsx
// GET /wiki/Front-End/frontend/Example
import { h } from '/node_modules/preact/dist/preact.mjs'
import { Component } from '/node_modules/preact/dist/preact.mjs'
import { $Example } from './style.css'

export default class Example extends Component {
  render() {
    return (h('div',{className:$Example},
      `Idio Web Server.`
    ))
  }
}

/* IDIO HOT RELOAD */
import { idioHotReload } from '/hot-reload'
if (idioHotReload) {
  let _idio = 0
  idioHotReload('wiki/Front-End/frontend/Example.jsx', async () => {
    _idio++
    const module = await import(`./Example?ihr=${_idio}`)

    return {
      module,
      classes: {
        'default': Example,
      },
    }
  })
}
```

<kbd>🖥 [Read more](https://github.com/idiocc/frontend#hot-reload)</kbd>

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/2.svg]]
</a></p>

## TODO & JSX Limitations

1. We could also transpile `require` statements into `import`s so that the browser can serve them properly, without having to polyfill the `require` method.
1. Comments are supported as long as `{}` and `<>` are balanced within them which is pretty normal if you're commenting blocks out.
    ```jsx
    import { render }  from 'preact'
    
    const example = 'hello'
    render(<div>
      {/* hello world */}
      {/* <span>Comment {example}</span> */}
    </div>)
    ```
    ```jsx
    import { render }  from 'preact'
    
    const example = 'hello'
    render(   h('div',{},
      /* hello world */
      /* <span>Comment {example}</span> */
    ))
    ```
1. No curly braces in components' attributes are allowed.
    ```jsx
    render(<div title="hello{world}"/>)
    ```
    ```jsx
    /Users/zavr/idiocc/idio/node_modules/@a-la/jsx/depack/jsx.js:194
          throw Error("Could not detect prop name");
          ^
    
    Error: Could not detect prop name
        at /Users/zavr/idiocc/idio/node_modules/@a-la/jsx/depack/jsx.js:194:13
        at Array.reduce (<anonymous>)
        at P (/Users/zavr/idiocc/idio/node_modules/@a-la/jsx/depack/jsx.js:189:13)
        at W (/Users/zavr/idiocc/idio/node_modules/@a-la/jsx/depack/jsx.js:409:27)
        at /Users/zavr/idiocc/idio/node_modules/@a-la/jsx/depack/jsx.js:444:7
        at Object.<anonymous> (/Users/zavr/idiocc/idio/node_modules/@a-la/jsx/depack/jsx.js:446:3)
        at Module._compile (internal/modules/cjs/loader.js:1158:30)
        at Module._extensions..js (internal/modules/cjs/loader.js:1178:10)
        at Object.h.<computed>.y._extensions.<computed> [as .js] (/Users/zavr/idiocc/idio/node_modules/alamode/compile/depack.js:51:7)
        at Module.load (internal/modules/cjs/loader.js:1002:32)
    ```
1. No `>` sign inside components is permitted. Use `&gt` or take comparisons outside JSX tag.
    ```jsx
    // won't work
    render(<div title="hello > world">
      {(length > 10) && <span>Next Page</span>}
    </div>)
    ```
    ```jsx
    evalmachine.<anonymous>:3
      ,(length > 10) && h('span',{},`Next Page`),
                                     ^^^^
    
    SyntaxError: Unexpected identifier
        at new Script (vm.js:88:7)
        at E (/Users/zavr/idiocc/idio/node_modules/@a-la/jsx/depack/jsx.js:84:5)
        at W (/Users/zavr/idiocc/idio/node_modules/@a-la/jsx/depack/jsx.js:402:11)
        at W (/Users/zavr/idiocc/idio/node_modules/@a-la/jsx/depack/jsx.js:416:10)
        at /Users/zavr/idiocc/idio/node_modules/@a-la/jsx/depack/jsx.js:444:7
        at Object.<anonymous> (/Users/zavr/idiocc/idio/node_modules/@a-la/jsx/depack/jsx.js:446:3)
        at Module._compile (internal/modules/cjs/loader.js:1158:30)
        at Module._extensions..js (internal/modules/cjs/loader.js:1178:10)
        at Object.h.<computed>.y._extensions.<computed> [as .js] (/Users/zavr/idiocc/idio/node_modules/alamode/compile/depack.js:51:7)
        at Module.load (internal/modules/cjs/loader.js:1002:32)
    ```
    ```jsx
    // updated
    const hasNextPage = length > 10
    render(<div title="hello &gt; world">
      {hasNextPage && <span>Next Page</span>}
    </div>)
    ```


















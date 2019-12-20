Session handles the cookies to implement state persistance with the browser.

<img src="https://raw.github.com/idiocc/core/master/images/session.svg?sanitize=true" align="left" height="100">

__<a name="type-sessionoptions">`SessionOptions`</a>__: Options for the session.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
  <th>Default</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>keys*</strong></td>
  <td><em>!Array&lt;string&gt;</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   A set of keys to be installed in <code>app.keys</code>.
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
  <td><em><a href="#type-koasessionconfig" title="Configuration passed to `koa-session`.">KoaSessionConfig</a></em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The <code>koa-session</code> configuration.
  </td>
 </tr>
</table>

__<a name="type-koasessionconfig">`KoaSessionConfig`</a>__: Configuration passed to `koa-session`.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
  <th>Default</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center">key</td>
  <td><em>string</em></td>
  <td rowSpan="3"><code>koa:sess</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Cookie key.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">maxAge</td>
  <td><em>(string | number)</em></td>
  <td rowSpan="3"><code>86400000</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   <code>maxAge</code> in ms with default of 1 day. Either a number or 'session'. <code>session</code> will result in a cookie that expires when session/browser is closed. Warning: If a session cookie is stolen, this cookie will never expire.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">overwrite</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>true</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Can overwrite or not.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">httpOnly</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>true</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   httpOnly or not.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">signed</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>true</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Signed or not.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">autoCommit</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>true</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Automatically commit headers.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">valid</td>
  <td colSpan="2"><em>(arg0: !_goa.Context, arg1: *) => boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td colSpan="2">
   The validation hook: valid session value before use it.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">beforeSave</td>
  <td colSpan="2"><em>(arg0: !_goa.Context, arg1: !KoaSession) => boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td colSpan="2">
   The hook before save session.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">genid</td>
  <td colSpan="2"><em>(arg0: !_goa.Context) => string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td colSpan="2">
   The way of generating external session id.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">store</td>
  <td><em>ContextStore</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   You can store the session content in external stores (Redis, MongoDB or other DBs) by passing options.store with three methods (these need to be async functions).
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">externalKey</td>
  <td><em>{ get: function(_goa.Context), set: function(_goa.Context, string) }</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   External key is used the cookie by default, but you can use options.externalKey to customize your own external key methods.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">ContextStore</td>
  <td colSpan="2"><em>(arg0: !_goa.Context) => ?</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td colSpan="2">
   If your session store requires data or utilities from context, <code>opts.ContextStore</code> is also supported.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">prefix</td>
  <td><em>string</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   If you want to add prefix for all external session id. It will not work if <code>options.genid(ctx)</code> present.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">encode</td>
  <td colSpan="2"><em>(arg0: !Object) => string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td colSpan="2">
   Use options.encode and options.decode to customize your own encode/decode methods.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">decode</td>
  <td colSpan="2"><em>(arg0: string) => !Object</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td colSpan="2">
   Use options.encode and options.decode to customize your own encode/decode methods.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">rolling</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Force a session identifier cookie to be set on every response. The expiration is reset to the original maxAge, resetting the expiration countdown.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">renew</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Renew session when session is nearly expired, so we can always keep user logged in.
  </td>
 </tr>
</table>

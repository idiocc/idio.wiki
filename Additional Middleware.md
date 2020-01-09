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
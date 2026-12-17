(custom-errors)=

# Custom error messages

Extension points in JupyterHub (such as [](authenticators-reference), [](spawners-reference), and custom handlers) can raise exceptions with custom messages and HTTP status codes when an operation is rejected or fails cleanly.

## Customizing errors with `tornado.web.HTTPError`

Handlers, `Authenticator` methods (such as `authenticate`, `check_allowed`, and `check_blocked_users`), and `Spawner` methods can raise a {py:class}`~tornado.web.HTTPError` to show a specific status code and message to users:

```python
from tornado import web

raise web.HTTPError(403, "informative message")
```

To separate what is logged on the Hub from what is rendered to users, JupyterHub checks for two optional attributes on raised exceptions:

- `.jupyterhub_message`: plain-text message shown to the user (on HTML error pages, the login form, and API JSON error responses). When `.jupyterhub_message` is set, the `HTTPError` `log_message` is still written to Hub logs, but not shown to the user.
- `.jupyterhub_html_message`: HTML-formatted message rendered on user-facing HTML pages (such as error pages, spawn-progress pages, and the login form). It should convey the same information as `.jupyterhub_message`, and may include formatted links for follow-up.
- `.headers`: optional mapping of HTTP response headers to copy onto the error response (supported on {py:class}`~tornado.web.HTTPError` subclasses).

If neither `.jupyterhub_html_message` nor `.jupyterhub_message` is set, the {py:class}`~tornado.web.HTTPError`'s `reason` or `log_message` is shown to the user.
For unhandled non-`HTTPError` exceptions, JupyterHub displays a generic `"Internal Server Error"` message instead of leaking internal tracebacks.

```python
from tornado import web

err = web.HTTPError(403, "User example failed external policy check")
err.jupyterhub_message = "Access denied. Contact support@example.org for access."
err.jupyterhub_html_message = (
    'Access denied. Contact <a href="mailto:support@example.org">support@example.org</a> for access.'
)
raise err
```

## Spawner errors with `SpawnException`

```{versionadded} 6.0
{class}`~jupyterhub.spawner.SpawnException` was added in JupyterHub 6.0.
```

In `Spawner` implementations, prefer raising {class}`~jupyterhub.spawner.SpawnException` instead of setting `.jupyterhub_message` and `.jupyterhub_html_message` manually on `HTTPError`.
`SpawnException` supports `message`, `message_html`, `log_message`, `status_code`, and a Prometheus metric `reason` label; see [](#spawn-errors) for details.
